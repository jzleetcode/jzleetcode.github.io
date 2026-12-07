---
author: JZ
pubDatetime: 2026-12-07T19:44:09Z
modDatetime: 2026-12-07T19:44:09Z
title: LeetCode 63 Unique Paths II
featured: true
tags:
  - a-array
  - a-dp
  - a-matrix
description:
  "Solutions for LeetCode 63, medium, tags: array, dynamic programming, matrix."
---

## Table of contents

## Description

Question link: [LeetCode 63](https://leetcode.com/problems/unique-paths-ii/).

You are given an `m x n` integer array `grid`. There is a robot initially located at the top-left corner (i.e., `grid[0][0]`). The robot tries to move to the bottom-right corner (i.e., `grid[m - 1][n - 1]`). The robot can only move either down or right at any point in time.

An obstacle and space are marked as `1` or `0` respectively in `grid`. A path that the robot takes cannot include any square that is an obstacle.

Return the number of possible unique paths that the robot can take to reach the bottom-right corner.

The testcases are generated so that the answer will be less than or equal to `2 * 10^9`.

```
Example 1:
Input: obstacleGrid = [[0,0,0],[0,1,0],[0,0,0]]
Output: 2
Explanation: There is one obstacle in the middle of the 3x3 grid above.
There are two ways to reach the bottom-right corner:
1. Right -> Right -> Down -> Down
2. Down -> Down -> Right -> Right

Example 2:
Input: obstacleGrid = [[0,1],[0,0]]
Output: 1

Constraints:
m == obstacleGrid.length
n == obstacleGrid[i].length
1 <= m, n <= 100
obstacleGrid[i][j] is 0 or 1.
```

## Idea

The only way into cell `(i, j)` is from above or from the left, so

$$
dp[i][j] =
\begin{cases}
0 & \text{if } grid[i][j] = 1 \\
dp[i-1][j] + dp[i][j-1] & \text{otherwise}
\end{cases}
$$

```
grid            dp (padded row 0 / col 0, dp[0][1] = 1 seeds the start)
                    0  1  2  3
0 0 0           0 | 0  1  0  0
0 1 0    =>     1 | 0  1  1  1
0 0 0           2 | 0  1  0  1     <- obstacle forces 0
                3 | 0  1  1  2     <- answer
```

**Solution 1, 1D rolling array.** Row `i` only needs row `i-1`. Keep one array `dp` of length `n`:
before the update `dp[j]` still holds "from above", and `dp[j-1]` already holds "from the left" in the current row,
so `dp[j] += dp[j-1]`. An obstacle resets `dp[j] = 0`. Seeding `dp[0] = 1` handles the start cell, including when it is blocked.

```
row 0: [1, 1, 1]
row 1: [1, 0, 1]   dp[1]=0 obstacle, dp[2]=1+0
row 2: [1, 1, 2]
```

Complexity: Time $O(mn)$ (outer loop $O(m)$, inner $O(n)$), Space $O(n)$.

**Solution 2, 2D table with padding.** Add an extra zero row and column so no boundary checks are needed;
`dp[0][1] = 1` makes `dp[1][1] = 1` when the start is free. Does not mutate the input.

Complexity: Time $O(mn)$, Space $O(mn)$.

Note: intermediate values may exceed the final answer bound in cells that cannot reach the target,
so C++ and Rust use 64-bit accumulators.

### Java

```java []
package dp;

/**
 * LeetCode 63, medium, Unique Paths II.
 */
public final class UniquePathsII {
    private UniquePathsII() {
    }

    // 1D rolling DP, time O(m*n), space O(n)
    public static int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int n = obstacleGrid[0].length;
        int[] dp = new int[n];
        dp[0] = 1;
        for (int[] row : obstacleGrid) { // outer O(m)
            for (int j = 0; j < n; j++) { // inner O(n), together O(m*n)
                if (row[j] == 1) {
                    dp[j] = 0;
                } else if (j > 0) {
                    dp[j] += dp[j - 1];
                }
            }
        }
        return dp[n - 1];
    }

    // 2D DP with padding, time O(m*n), space O(m*n)
    public static int uniquePathsWithObstacles2D(int[][] obstacleGrid) {
        int m = obstacleGrid.length, n = obstacleGrid[0].length;
        int[][] dp = new int[m + 1][n + 1];
        dp[0][1] = 1;
        for (int i = 1; i <= m; i++) { // outer O(m)
            for (int j = 1; j <= n; j++) { // inner O(n), together O(m*n)
                if (obstacleGrid[i - 1][j - 1] == 0) {
                    dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
                }
            }
        }
        return dp[m][n];
    }
}
```

### Python

```python []
"""LeetCode 63 Unique Paths II, medium"""
from typing import List


class Solution:
    """1D rolling DP"""

    def uniquePathsWithObstacles(self, obstacleGrid: List[List[int]]) -> int:
        n = len(obstacleGrid[0])
        dp = [0] * n  # space O(n)
        dp[0] = 1
        for row in obstacleGrid:  # outer O(m)
            for j in range(n):  # inner O(n), together O(m*n)
                if row[j] == 1:
                    dp[j] = 0
                elif j > 0:
                    dp[j] += dp[j - 1]
        return dp[-1]


class Solution2:
    """2D DP, does not mutate input"""

    def uniquePathsWithObstacles(self, obstacleGrid: List[List[int]]) -> int:
        m, n = len(obstacleGrid), len(obstacleGrid[0])
        dp = [[0] * (n + 1) for _ in range(m + 1)]  # space O(m*n)
        dp[0][1] = 1
        for i in range(1, m + 1):  # outer O(m)
            for j in range(1, n + 1):  # inner O(n), together O(m*n)
                if obstacleGrid[i - 1][j - 1] == 0:
                    dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
        return dp[m][n]
```

### C++

```cpp []
#ifndef UNIQUEPATHSII_HPP
#define UNIQUEPATHSII_HPP
#include <vector>

using namespace std;

// LeetCode 63: Unique Paths II
class Solution {
public:
    // 1D rolling DP, time O(m*n), space O(n)
    int uniquePathsWithObstacles(vector<vector<int>> &obstacleGrid) {
        size_t n = obstacleGrid[0].size();
        vector<long long> dp(n, 0);
        dp[0] = 1;
        for (const auto &row : obstacleGrid) { // outer O(m)
            for (size_t j = 0; j < n; ++j) { // inner O(n), together O(m*n)
                if (row[j] == 1) dp[j] = 0;
                else if (j > 0) dp[j] += dp[j - 1];
            }
        }
        return static_cast<int>(dp[n - 1]);
    }

    // 2D DP with padding, time O(m*n), space O(m*n)
    int uniquePathsWithObstacles2D(vector<vector<int>> &obstacleGrid) {
        size_t m = obstacleGrid.size(), n = obstacleGrid[0].size();
        vector<vector<long long>> dp(m + 1, vector<long long>(n + 1, 0));
        dp[0][1] = 1;
        for (size_t i = 1; i <= m; ++i) { // outer O(m)
            for (size_t j = 1; j <= n; ++j) { // inner O(n), together O(m*n)
                if (obstacleGrid[i - 1][j - 1] == 0) dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
            }
        }
        return static_cast<int>(dp[m][n]);
    }
};

#endif //UNIQUEPATHSII_HPP
```

### Rust

```rust []
//! LeetCode 63, medium, Unique Paths II.
pub struct Solution;

impl Solution {
    /// 1D rolling DP, time O(m*n), space O(n)
    pub fn unique_paths_with_obstacles(obstacle_grid: Vec<Vec<i32>>) -> i32 {
        let n = obstacle_grid[0].len();
        let mut dp = vec![0i64; n];
        dp[0] = 1;
        for row in &obstacle_grid {
            // outer O(m)
            for j in 0..n {
                // inner O(n), together O(m*n)
                if row[j] == 1 {
                    dp[j] = 0;
                } else if j > 0 {
                    dp[j] += dp[j - 1];
                }
            }
        }
        dp[n - 1] as i32
    }

    /// 2D DP with padding, time O(m*n), space O(m*n)
    pub fn unique_paths_with_obstacles_2d(obstacle_grid: Vec<Vec<i32>>) -> i32 {
        let (m, n) = (obstacle_grid.len(), obstacle_grid[0].len());
        let mut dp = vec![vec![0i64; n + 1]; m + 1];
        dp[0][1] = 1;
        for i in 1..=m {
            for j in 1..=n {
                if obstacle_grid[i - 1][j - 1] == 0 {
                    dp[i][j] = dp[i - 1][j] + dp[i][j - 1];
                }
            }
        }
        dp[m][n] as i32
    }
}

```

