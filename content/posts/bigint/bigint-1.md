+++
title = 'BigInt 구현해보기 - 1'
date = '2026-12-18T15:04:15+09:00'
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

# BigInt 구현기 - 1

## 개요

BigInt를 Rust로 구현해보자.
Big Integers crate 중 [num-bigint](https://github.com/rust-num/num-bigint)의 소스코드를 읽어보고, 따라 구현해보며 큰 수를 다루는 코드를 익혀본다.

## 1. 데이터 설계

BigInt를 구현할 때 데이터를 저장하는 방법을 2가지로 생각했다.

1. 10진수 그대로 적당한 자릿수 단위로 잘라서 저장
2. 2진수로 변환하여 가능한 모든 비트를 사용해서 저장

```rust
let s = "1234567890123456789012345678901234567890";
// 1번. 10진수를 8자리씩 잘라서 그대로 사용. 낮은 자릿수가 먼저
let v1 = vec![34567890, 56789012, 78901234, 90123456, 12345678];
// 2번. 2진수를 64비트 공간마다 저장하여 사용(2^64진법). 낮은 자릿수가 먼저
let v2 = vec![0xacbc5f96ce3f0ad2,  // 12446928571455179474
              0xa0c92075c0dbf3b8,  // 11585827206506214328
              0x0000000000000003]; // 3
```
```
  12446928571455179474 × 1      =                     12446928571455179474
+ 11585827206506214328 × 2^64   =  213720789360641398609774928034474754048
+                    3 × 2^128  = 1020847100762815390390123822295304634368
---------------------------------------------------------------------------
                                  1234567890123456789012345678901234567890
```

1번 방법은 구현이 간단하고, 10진수 입/출력이 빠른 장점이 있지만 2번 방법에 비해 연산이 다소 느리다.
2번 방법은 연산에서 이점이 있지만 구현이 다소 복잡하고, 10진수로 변환이 느리다.

1번 방법도 가능한 긴 단위로 자른다면 2번 방법에 비해 공간효율성이 크게 차이나지 않는다. 예를 들어 `u64`에 19자리씩 저장하면 64비트 중 약 63.1비트(98.6%)를 사용한다.
이 글에서는 `num-bigint`와 같은 2번 방법으로 구현한다. 10진수 입/출력보다 연산 성능이 중요하고, 자리 올림이나 비트 연산을 CPU가 다루는 단위 그대로 처리할 수 있기 때문이다.

## 2. 정의 및 생성자 구현

먼저 부호가 없는 `BigUInt`를 구현한다. 부호 있는 `BigInt`는 `BigUInt`에 부호만 더해 만들 수 있다. `num-bigint`도 같은 구조로 되어 있다.

```rust
pub struct BigUInt {
    data: Vec<u64>,
}

impl BigUInt {
    pub fn zero() -> Self {
        Self { data: vec![] }
    }

    pub fn is_zero(&self) -> bool {
        self.data.is_empty()
    }
}

impl From<u32> for BigUInt {
    fn from(value: u32) -> Self {
        if value == 0 {
            Self::zero()
        } else {
            Self {
                data: vec![value as u64],
            }
        }
    }
}

impl From<u64> for BigUInt {
    fn from(value: u64) -> Self {
        if value == 0 {
            Self::zero()
        } else {
            Self { data: vec![value] }
        }
    }
}
```
