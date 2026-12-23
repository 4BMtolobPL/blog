+++
title = "BigInt 구현해보기 - 3"
date = "2026-12-23T02:07:03+09:00"
#dateFormat = "2006-01-02" # This value can be configured for per-post date formatting
author = "KimTalmo"
authorTwitter = "" #do not include @
cover = ""
tags = ["rust", "bigint"]
keywords = ["rust", "bigint"]
description = "`num-bigint`를 참고하여 BigInt 구현해보기"
showFullContent = false
readingTime = false
hideComments = false
+++

# BigInt 구현기 - 3

BigUInt 덧셈 구현하기

## 1. 설계

부호 없는 덧셈은 특별히 신경 쓸 게 없이 간단하다!
학창 시절에 배웠듯이 낮은 자리부터 더하며 올림이 발생하면 같이 더해준다.

`num-bigint`에서는 내부적으로 `_addcarry_u64` 같은 intrinsic 함수를 호출하여 좀 더 효율적으로 동작하지만, 여기서는 코드를 이해하기 쉽도록 `carrying_add` 메서드를 사용하였다.
또한 `num-bigint`는 32비트 환경에서는 `u32`를 자리 단위로 사용하는 등 분기가 있지만, 여기서는 64비트 환경만 고려하여 `u64`로 고정하였다.

## 2. 구현

```rust
fn add(lhs: &mut [u64], rhs: &[u64]) -> bool {
    debug_assert!(lhs.len() >= rhs.len());

    let mut carry = false;
    let (lhs_low, lhs_high) = lhs.split_at_mut(rhs.len());

    for (l, r) in lhs_low.iter_mut().zip(rhs) {
        (*l, carry) = l.carrying_add(*r, carry);
    }

    if carry {
        for l in lhs_high {
            (*l, carry) = l.carrying_add(0, carry);
            if !carry {
                break;
            }
        }
    }

    carry
}
```

두 `u64` 슬라이스를 받아 덧셈을 수행하는 함수이다.
`lhs`가 반드시 `rhs`보다 크거나 같아야 하고, `lhs`의 범위를 벗어나는 올림이 발생하는지 여부를 반환한다.

```rust
impl AddAssign<&Self> for BigUInt {
    fn add_assign(&mut self, rhs: &Self) {
        let mut other = rhs.data.as_slice();

        if self.data.len() < rhs.data.len() {
            let (other_low, other_high) = other.split_at(self.data.len());
            self.data.extend_from_slice(other_high);
            other = other_low;
        }
        let carry = add(&mut self.data, other);
        if carry {
            self.data.push(1);
        }
    }
}
```

`AddAssign` trait를 구현하여 `+=` 연산자를 사용할 수 있게 한다.
이때, `add(a, b)` 함수는 `a.len() >= b.len()`이어야 하기 때문에 `self`와 `rhs`의 길이를 비교하여 `self`의 길이가 크거나 같다면 그대로, `rhs`의 길이가 크다면 그 부분을 잘라 `self`에 붙여준다.

```rust
impl Add<&Self> for BigUInt {
    type Output = Self;

    fn add(mut self, rhs: &Self) -> Self::Output {
        self += rhs;
        self
    }
}
```

`+=`를 이용해 간단하게 `Add` trait를 구현한다.

## 3. 기타 trait 구현

위 코드는 `a + &b`, `a += &b`를 구현하였다. 나머지 `a + b`, `&a + b`, `&a + &b`, `a += b`는 이를 이용해 구현할 수 있다.
`num-bigint`에서는 `a + b`의 경우 `capacity`가 큰 쪽에 더해 재할당을 줄이는 최적화를 하였으며, `&a + b`는 소유권을 가진 `b`를 사용하도록 `b + &a` 형태로 바꿔 사용하였다.
