---
author: JZ
pubDatetime: 2026-12-11T19:39:44Z
modDatetime: 2026-12-11T19:39:44Z
title: LeetCode 1552 Magnetic Force Between Two Balls
featured: true
tags:
  - a-binary-search
  - a-greedy
  - a-sorting
description: "Solutions for LeetCode 1552, medium, tags: array, binary search, greedy, sorting."
---

## Table of contents

## Description

Question Link: [LeetCode 1552](https://leetcode.com/problems/magnetic-force-between-two-balls/description/)

Rick has $n$ baskets at distinct positions and $m$ balls. Place every ball in a different basket so that the minimum distance between any two balls is as large as possible. The magnetic force between balls at positions $x$ and $y$ is $|x-y|$.

**Example 1:**

```
Input: position = [1,2,3,4,7], m = 3
Output: 3
Explanation: Place the balls at positions 1, 4, and 7. The minimum distance is 3.
```

```
position: 1  2  3  4  7
balls:    B        B     B
gaps:        3        3
```

**Example 2:**

```
Input: position = [5,4,3,2,1,1000000000], m = 2
Output: 999999999
Explanation: The two balls can be placed at the endpoints.
```

**Constraints:**

- `n == position.length`
- `2 <= n <= 10^5`
- `1 <= position[i] <= 10^9`
- All integers in `position` are distinct.
- `2 <= m <= position.length`

## Idea

Sort the basket positions. For a candidate minimum distance $d$, place the first ball in the leftmost basket, then scan right and place each next ball in the earliest basket at least $d$ away from the last one.

This greedy choice leaves as much room as possible for the remaining balls. If it cannot place all $m$ balls, no other placement can: choosing a later basket for any ball only leaves less room afterward. A candidate distance is feasible when the scan places all balls.

Feasibility is monotonic. If distance $d$ is feasible, every smaller distance is feasible too, so binary search for the largest feasible distance. The search upper bound is $\lfloor(\max(position)-\min(position))/(m-1)\rfloor$: the $m-1$ gaps between placed balls must fit inside the full span. Using the upper midpoint makes the search converge on the maximum feasible value.

Complexity: Sorting takes $O(n \log n)$. Binary search evaluates $O(\log S)$ candidates, and each greedy check takes $O(n)$, for total time $O(n \log n + n \log S)$, where $S = \max(position)-\min(position)$. The greedy scan uses $O(1)$ extra space. Python creates a sorted copy and uses $O(n)$ space; Java, C++, and Rust sort in place.

### Java

```java []
package binary_search;

import java.util.Arrays;

/**
 * LeetCode 1552, medium, tags: array, binary search, sorting.
 * Place m balls in distinct baskets to maximize the minimum distance between any two balls.
 */
public final class MagneticForce {

    private MagneticForce() {
    }

    /**
     * Sorts position in place. O(n log n + n log(R + 1)) time for coordinate range R.
     * The search uses O(1) extra space apart from the sort.
     */
    public static int maxDistance(int[] position, int m) {
        Arrays.sort(position);
        int low = 1;
        // The m - 1 gaps must fit within the full coordinate range.
        int high = (position[position.length - 1] - position[0]) / (m - 1);
        while (low < high) {
            int gap = low + (high - low + 1) / 2;
            if (canPlaceBalls(position, m, gap)) {
                low = gap;
            } else {
                high = gap - 1;
            }
        }
        return low;
    }

    private static boolean canPlaceBalls(int[] position, int m, int gap) {
        int placed = 1;
        int last = position[0];
        for (int i = 1; i < position.length; i++) {
            // The earliest eligible basket leaves the most room for remaining balls.
            if (position[i] - last >= gap) {
                last = position[i];
                placed++;
                if (placed == m) {
                    return true;
                }
            }
        }
        return false;
    }
}
```

### Python

```python []
class Solution:
    def max_distance(self, position: list[int], m: int) -> int:
        """Binary search the largest feasible minimum gap.

        Sorting takes O(n log n); each of O(log D) checks scans O(n), where
        D is the distance between the end positions. The sorted copy uses O(n)
        space.
        """
        positions = sorted(position)
        low, high = 1, positions[-1] - positions[0]

        while low < high:  # O(log D) candidate distances
            distance = (low + high + 1) // 2
            balls = 1
            last_position = positions[0]

            for current in positions[1:]:  # O(n) greedy feasibility check
                if current - last_position >= distance:
                    balls += 1
                    last_position = current
                    if balls == m:
                        break

            if balls == m:
                low = distance
            else:
                high = distance - 1

        return low
```

### C++

```cpp []
#pragma once

#include <algorithm>
#include <cstddef>
#include <vector>

class MagneticForce {
public:
    // O(n log n + n log D) time for coordinate span D, O(log n) sorting stack space.
    int maxDistance(std::vector<int>& position, int m) {
        std::sort(position.begin(), position.end());
        int low = 1;
        // The m - 1 gaps must all fit within the span of the baskets.
        int high = (position.back() - position.front()) / (m - 1);

        while (low < high) {
            int distance = low + (high - low + 1) / 2;
            if (canPlace(position, m, distance)) {
                low = distance;
            } else {
                high = distance - 1;
            }
        }
        return low;
    }

private:
    static bool canPlace(const std::vector<int>& position, int m, int distance) {
        int placed = 1;
        int last = position.front();
        for (std::size_t i = 1; i < position.size(); ++i) {
            if (position[i] - last < distance) {
                continue;
            }
            // Taking the earliest eligible basket leaves the most room for later balls.
            last = position[i];
            if (++placed == m) {
                return true;
            }
        }
        return false;
    }
};
```

### Rust

```rust []
/// LeetCode 1552 - Magnetic Force Between Two Balls
pub struct Solution;

impl Solution {
    /// Returns the largest minimum distance between any two of the `m` balls.
    /// Sorting and binary search take O(n log n + n log D) time, where D is
    /// the maximum feasible distance; sorting is in place.
    pub fn max_distance(mut position: Vec<i32>, m: i32) -> i32 {
        position.sort_unstable();

        let span = position[position.len() - 1] - position[0];
        let mut lo = 1;
        // The m - 1 gaps between consecutive balls fit within the span.
        let mut hi = span / (m - 1);

        while lo < hi {
            let mid = lo + (hi - lo + 1) / 2;
            if Self::can_place_balls(&position, m, mid) {
                lo = mid;
            } else {
                hi = mid - 1;
            }
        }

        lo
    }

    /// Greedily tests a distance in O(n) time and O(1) extra space.
    fn can_place_balls(position: &[i32], m: i32, min_gap: i32) -> bool {
        let mut placed = 1;
        let mut last = position[0];

        for &basket in &position[1..] {
            if basket - last >= min_gap {
                placed += 1;
                if placed == m {
                    return true;
                }
                last = basket;
            }
        }

        false
    }
}
```
