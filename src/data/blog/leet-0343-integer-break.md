---
author: JZ
pubDatetime: 2026-12-10T19:43:26Z
modDatetime: 2026-12-10T19:43:26Z
title: LeetCode 343 Integer Break
featured: true
tags:
  - a-dp
  - a-greedy
  - a-math
description:
  "Solutions for LeetCode 343, medium, tags: dynamic programming, greedy, math."
---

## Table of contents

## Description

Question Link: [LeetCode 343](https://leetcode.com/problems/integer-break/description/)

Given an integer `n`, split it into at least two positive integers whose sum is `n`. Return the largest possible product of those integers.

Example: `n = 10` can be split as `3 + 3 + 4`, giving a product of `36`.

**Constraints:**

- `2 <= n <= 58`

## Idea1: Greedily take factors of 3

For any part `x >= 5`, replacing it with `3` and `x - 3` increases the product, since `3 * (x - 3) > x`. So keep taking factors of `3` until the remainder is at most `4`.

The remainder `4` stays whole because `2 * 2` also produces `4`. If the remainder were `1`, it is better to keep `4` (`2 * 2`) than to use `3 + 1` (`3 * 1`). For `n <= 3`, the answer is `n - 1` because the split must contain at least two numbers.

```text
n = 10
take 3 -> remainder 7, product 3
take 3 -> remainder 4, product 9
stop    -> 9 * 4 = 36

10 = 3 + 3 + 4
```

Complexity: Time $O(n)$ — each loop removes `3` from the remaining sum. Space $O(1)$.

## Idea2: Bottom-up dynamic programming

Let `best[total]` be the maximum product obtainable by splitting `total` into at least two positive integers. Try each possible first part. The remainder can either stay whole or be split further, so compare `first * (total - first)` with `first * best[total - first]`.

The nested loops try every first part for every total. Complexity: Time $O(n^2)$, Space $O(n)$.

### Java

```java []
public final class IntegerBreak {

    private IntegerBreak() {
    }

    // O(n) time, O(1) extra space.
    public static int integerBreakGreedy(int n) {
        if (n <= 3) return n - 1;

        int product = 1;
        while (n > 4) { // take a factor of 3 on each O(n) iteration
            product *= 3;
            n -= 3;
        }
        return product * n;
    }

    // O(n^2) time, O(n) space.
    public static int integerBreakDP(int n) {
        int[] best = new int[n + 1];
        best[1] = 1;

        for (int total = 2; total <= n; total++) { // O(n) totals
            for (int first = 1; first < total; first++) { // O(n) splits per total
                int remainder = total - first;
                best[total] = Math.max(best[total], first * Math.max(remainder, best[remainder]));
            }
        }
        return best[n];
    }
}
```

### Python

```python []
class Solution:
    """Greedy split into threes: O(n) time and O(1) extra space."""

    def integerBreak(self, n: int) -> int:
        if n <= 3:
            return n - 1

        product = 1
        while n > 4:  # O(n) iterations, taking one factor of 3 each time
            product *= 3
            n -= 3
        return product * n


class Solution2:
    """Bottom-up dynamic programming: O(n^2) time and O(n) extra space."""

    def integerBreak(self, n: int) -> int:
        best = [0] * (n + 1)
        best[1] = 1
        for total in range(2, n + 1):  # O(n)
            for first in range(1, total):  # O(n), together O(n^2)
                best[total] = max(best[total], first * max(total - first, best[total - first]))
        return best[n]
```

### C++

```cpp []
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
public:
    // O(n) time, O(1) extra space.
    int integerBreakGreedy(int n) {
        if (n <= 3) return n - 1;

        int product = 1;
        while (n > 4) {
            product *= 3;
            n -= 3;
        }
        return product * n;
    }

    // O(n^2) time, O(n) space.
    int integerBreakDP(int n) {
        vector<int> best(n + 1, 0);
        best[1] = 1;
        for (int total = 2; total <= n; total++) {
            for (int first = 1; first < total; first++) {
                best[total] = max(best[total], first * max(total - first, best[total - first]));
            }
        }
        return best[n];
    }
};
```

### Rust

```rust []
pub struct Solution;

impl Solution {
    /// Greedy split into 3s. O(n) time, O(1) space.
    pub fn integer_break_greedy(mut n: i32) -> i32 {
        if n <= 3 {
            return n - 1;
        }

        let mut product = 1;
        while n > 4 {
            product *= 3;
            n -= 3;
        }
        product * n
    }

    /// Bottom-up DP. O(n^2) time, O(n) space.
    pub fn integer_break_dp(n: i32) -> i32 {
        let n = n as usize;
        let mut best = vec![0; n + 1];
        best[1] = 1;

        for total in 2..=n {
            for first in 1..total {
                let remaining = total - first;
                let best_remainder = (remaining as i32).max(best[remaining]);
                best[total] = best[total].max(first as i32 * best_remainder);
            }
        }
        best[n]
    }
}
```
