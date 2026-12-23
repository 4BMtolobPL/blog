+++
title = 'BigInt 구현해보기 - 2'
date = '2026-12-19T15:27:38+09:00'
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

# BigInt 구현기 - 2

10진수 문자열을 BigUInt로 만들기

## 1. 설계

여러 자릿수의 수는 아래처럼 생각할 수 있다.
```math
12345 = 1 * 10^4 + 2 * 10^3 + 3 * 10^2 + 4 * 10^1 + 5 * 10^0
```

문자열 `let s = "12345"`가 주어졌을 때 `s.chars()`로 한 글자씩 주어진다면 아래처럼 수를 구할 수 있다.
```rust
let s = "12345";
let mut acc = 0;
for c in s.chars() {
    let x = c.to_digit(10).unwrap();
    acc = acc * 10 + x;
}
println!("{acc}"); // 12345
```


아주 긴 문자열이 주어진다면 일정 단위로 끊어서 수로 변환할 수 있다.
```rust
let s = "1234567890123456789012345678901234567890";
let v: Vec<char> = s.chars().collect();

let mut acc = 0;
for chunk in v
    .rchunks(8)
    .map(|chunk| chunk.iter().collect::<String>())
    .rev()
{
    let x: u64 = chunk.parse().unwrap();
    acc = acc * 10_u64.pow(8) + x;
}
```
문자열을 8자리씩 끊어서 앞에서부터 가져온 후, 기존값에 10^8을 곱하고 새 값을 더하는 코드이다.
물론 그대로 사용하면 acc가 overflow하여 작동하지 않는다.

## 2. 2진수로의 변환

여기가 혼자 BigInt를 구현할 때 난관이었다. 큰 자리의 10진수를 어떻게 2진수로 변환해야 할까?
`num-bigint`의 코드를 읽어보고 2진수로 변환할 필요가 없다는 것을 깨달았다!
컴퓨터의 수는 이미 2진수이기 때문에 위 아이디어를 그대로 사용하되 저장은 2진수로 할 수 있었다.

아래는 최적화 등의 코드를 빼고 간단하게 구현한 코드이다. 빈 문자열을 포함한 19자리 이하의 입력은 별도로 처리할 예정이라 여기서는 다루지 않는다.
```rust
#[derive(Debug)]
pub struct ParseBigUIntError;

impl FromStr for BigUInt {
    type Err = ParseBigUIntError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let v: Vec<u8> = s
            .chars()
            .map(|c| c.to_digit(10).map(|x| x as u8).ok_or(ParseBigUIntError))
            .collect::<Result<Vec<u8>, ParseBigUIntError>>()?;

        let power: usize = 19;
        let base = 10_u64.pow(power as u32);
        const RADIX: u64 = 10;

        let r = v.len() % power;
        let i: usize = if r == 0 { power } else { r };
        let (head, tail) = v.split_at(i);

        let first = head.iter().fold(0, |acc, &d| acc * RADIX + d as u64);
        let mut data: Vec<u64> = vec![first];

        for chunk in tail.chunks(power) {
            // 기존 값을 base만큼 곱하기
            if data.last() != Some(&0) {
                data.push(0); // 올림이 발생할 수 있으니 미리 한 개 push
            }

            let mut carry: u128 = 0;
            for d in data.iter_mut() {
                carry += (*d as u128) * (base as u128); // 기존 값에 base를 곱하기
                let lo = carry as u64; // 하위 64비트
                carry >>= 64; // 상위 64비트는 올림
                *d = lo; // 하위 자리를 data에 저장하고 올라가기
            }

            debug_assert!(carry == 0); // 더 이상 올림이 없어야 한다.

            // 여기부터 새로운 값 chunk를 더하기
            let n = chunk.iter().fold(0, |acc, &d| acc * RADIX + d as u64);
            let (sum, mut carry) = data[0].overflowing_add(n);
            data[0] = sum;

            for d in data.iter_mut().skip(1) {
                if !carry {
                    break;
                }
                if *d == u64::MAX {
                    *d = 0;
                } else {
                    *d += 1;
                    carry = false;
                }
            }
        }

        while data.last() == Some(&0) {
            data.pop();
        }

        Ok(Self { data })
    }
}
```

## 3. 코드 설명

```rust
let v: Vec<u8> = s
    .chars()
    .map(|c| c.to_digit(10).map(|x| x as u8).ok_or(ParseBigUIntError))
    .collect::<Result<Vec<u8>, ParseBigUIntError>>()?;
```
우선 주어진 문자열을 한 자리씩 끊어 `u8`로 변환하고 `Vec<u8>`로 만들어줬다. (big-endian)



```rust
let power: usize = 19;
let base = 10_u64.pow(power as u32);
const RADIX: u64 = 10;
```
`u64`공간에 저장할 것이기 때문에 `u64::MAX = 18_446_744_073_709_551_615`에서 사용할 수 있는 제일 긴 길이 `19`, 뒤 연산에서 사용할 `base`와 `RADIX`를 저장한다.

```rust
let r = v.len() % power;
let i: usize = if r == 0 { power } else { r };
let (head, tail) = v.split_at(i);

// let s = "1234567890123456789012345678901234567890"; 일 때
// head = [1, 2]
// tail = [3, 4, 5, ...] (38개)
let first = head.iter().fold(0, |acc, &d| acc * RADIX + d as u64);
let mut data: Vec<u64> = vec![first];
```

뒤에서부터 `power`씩 끊었을 때 남는 나머지 `first`를 `data`에 저장한다.


```rust
for chunk in tail.chunks(power) {
    // 기존 값을 base만큼 곱하기
    if data.last() != Some(&0) {
        data.push(0); // 올림이 발생할 수 있으니 미리 한 개 push
    }
    
    let mut carry: u128 = 0;
    for d in data.iter_mut() {
        carry += (*d as u128) * (base as u128); // 기존 값에 base를 곱하기
        let lo = carry as u64; // 하위 64비트
        carry >>= 64; // 상위 64비트는 올림
        *d = lo; // 하위 자리를 data에 저장하고 올라가기
    }

    debug_assert!(carry == 0); // 더 이상 올림이 없어야 한다.
```

제일 중요한 메인 루프의 앞부분이다.
`data`에 저장되어 있던 값을 `base`만큼 곱해주는 코드이다. `1. 설계`에서 10씩 곱해주는 것과 같다고 보면 된다.
이때 `carry`의 하위 64비트만 `data`에 저장하고 상위 64비트는 오른쪽으로 64비트만큼 shift해서 다음 연산에 사용(올림) 할 수 있게 한다.
컴퓨터의 정수가 이미 2진수인 점을 이용하여 2진수 변환 과정을 거치지 않고 효율적으로 저장할 수 있다.
`u64` 두 개를 곱한 값에 `u64` 크기의 올림을 더해도 최댓값은 `(2^64 - 1) * 2^64`라서 `u128`을 넘지 않는다.
또한 `base`는 `2^64`보다 작으므로 한 번 곱할 때 늘어나는 자리는 최대 한 칸이다. 그래서 `push(0)`은 한 번이면 충분하고, 루프가 끝나면 `carry`는 항상 0이다.

```rust
    // 여기부터 새로운 값 chunk를 더하기
    let n = chunk.iter().fold(0, |acc, &d| acc * RADIX + d as u64);
    let (sum, mut carry) = data[0].overflowing_add(n);
    data[0] = sum;

    for d in data.iter_mut().skip(1) {
        if !carry {
            break;
        }
        if *d == u64::MAX {
            *d = 0;
        } else {
            *d += 1;
            carry = false;
        }
    }
}
```

메인 루프의 뒷부분이다.
새 값을 그대로 더해주는 코드이다. 이때 올림이 발생하면 다음 자리로 올려준다.

```rust
while data.last() == Some(&0) {
    data.pop();
}

Ok(Self { data })
```
미리 `push(0)`해둔 자리가 사용되지 않으면 최상위에 0이 남게 된다. 최상위 0을 제거하고 `Ok()`로 감싸 반환한다.

청크를 하나 더할 때마다 `data` 전체에 `base`를 곱하므로, 자릿수 n에 대해 시간 복잡도는 O(n²)이다. 한 글자씩 처리하지 않고 19자리씩 묶으면 반복 횟수는 줄지만, 복잡도 자체는 그대로이다.

## 4. 테스트
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn from_str_test() {
        assert_eq!(
            "1234567890123456789012345678901234567890"
                .parse::<BigUInt>()
                .unwrap()
                .data,
            vec![0xacbc5f96ce3f0ad2, 0xa0c92075c0dbf3b8, 0x0000000000000003]
        );
    }
}
```
