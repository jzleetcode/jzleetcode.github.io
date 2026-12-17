---
author: JZ
pubDatetime: 2026-12-17T19:41:21Z
modDatetime: 2026-12-17T19:41:21Z
title: LeetCode 1732 Find the Highest Altitude
featured: true
tags:
  - a-prefix-sum
description: "Solutions for LeetCode 1732, easy, tags: array, prefix sum."
---

## Table of contents

## Description

A cyclist starts at altitude `0` and visits `n + 1` points numbered `0` through `n`. Each `gain[i]` is the signed change in altitude from point `i` to point `i + 1`. Return the highest altitude among all points, including the start. [LeetCode 1732](https://leetcode.com/problems/find-the-highest-altitude/description/)

```text
gain      =     -5  +1  +5   0  -7
point     =  0   1   2   3   4   5
altitude  =  0  -5  -4   1   1  -6
highest   =  0   0   0   1   1   1
```

The highest altitude is `1`, reached at points 3 and 4. For `gain = [-4, -3, -2, -1, 4, 3, 2]`, every point after the start is below zero, so the answer is `0`.

**Constraints**

- `n == gain.length`
- `1 <= n <= 100`
- `-100 <= gain[i] <= 100`

## Idea

The altitude at each point is the prefix sum of the gains up to that point. Keep two variables, `altitude` for the current prefix sum and `highest` for the largest altitude seen so far. Initialize both to zero to include the starting point.

For each gain, add it to `altitude` and update `highest` with the resulting altitude. After processing the first `k` gains, `altitude` is the altitude at point `k` and `highest` is the maximum over points `0` through `k`. At the end, that maximum covers the entire route.

The scan takes $O(n)$ time and $O(1)$ auxiliary space.

### Java

```java []
package array;

/**
 * LeetCode 1732, easy, tags: array, prefix sum.
 */
public final class FindHighestAltitude {
    private FindHighestAltitude() {}

    /** Returns the highest altitude, including the starting point at zero. O(n) time, O(1) space. */
    public static int largestAltitude(int[] gain) {
        int altitude = 0;
        int highest = 0;
        for (int change : gain) {
            altitude += change;
            highest = Math.max(highest, altitude);
        }
        return highest;
    }
}
```

### Python

```python []
"""LeetCode 1732 Find the Highest Altitude."""


class Solution:
    def largestAltitude(self, gain: list[int]) -> int:
        """Return the largest prefix altitude in O(n) time and O(1) space."""
        altitude = highest = 0
        for change in gain:
            altitude += change
            highest = max(highest, altitude)
        return highest
```

### C++

```cpp []
#ifndef FINDTHEHIGHESTALTITUDE_HPP
#define FINDTHEHIGHESTALTITUDE_HPP

#include <algorithm>
#include <vector>

class Solution {
public:
    int largestAltitude(std::vector<int>& gain) {
        int altitude = 0;
        int highest = 0;

        // One pass takes O(n) time and O(1) extra space.
        for (int change : gain) {
            altitude += change;
            highest = std::max(highest, altitude);
        }

        return highest;
    }
};

#endif // FINDTHEHIGHESTALTITUDE_HPP
```

### Rust

```rust []
/// LeetCode 1732. Find the Highest Altitude.
pub struct Solution;

impl Solution {
    /// Scans the gains in O(n) time using O(1) auxiliary space.
    pub fn largest_altitude(gain: Vec<i32>) -> i32 {
        let mut altitude = 0;
        let mut highest = 0;
        for change in gain {
            altitude += change;
            highest = highest.max(altitude);
        }
        highest
    }
}
```
