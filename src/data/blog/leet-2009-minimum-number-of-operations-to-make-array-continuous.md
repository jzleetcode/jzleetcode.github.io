---
author: JZ
pubDatetime: 2026-12-06T19:40:37Z
modDatetime: 2026-12-06T19:40:37Z
title: LeetCode 2009 Minimum Number of Operations to Make Array Continuous
featured: true
tags:
  - a-array
  - a-sorting
  - a-sliding-window
  - a-binary-search
description: "Solutions for LeetCode 2009, medium, tags: array, sorting, sliding window, binary search."
---

## Table of contents

## Description

Question Link: [LeetCode 2009](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-continuous/description/)

A continuous array of length `n` contains `n` distinct consecutive integers. In one operation, choose any index and replace its value with any integer. Return the fewest operations needed to make `nums` continuous.

**Constraints:**

- $1 \leq nums.length \leq 10^5$
- $1 \leq nums[i] \leq 10^9$

## Idea

A target continuous array corresponds to an integer interval of width `n`, from `start` through `start + n - 1`. Keep the distinct input values inside that interval and replace every other element. Duplicate values count once because a continuous array cannot contain duplicates.

It is enough to consider each distinct input value as the interval's start. Given any target interval, let `v` be the smallest input value it keeps. Moving the start to `v` also moves the right edge right, so every kept value remains inside the interval.

For example, with `nums = [1, 2, 2, 3]`, the array length is four. The interval `[1, 4]` keeps three distinct values, so one duplicate is replaced:

```text
nums:      [1, 2, 2, 3]
keep:       1  2     3
target:    [1, 2, 3, 4]
replace:          2 -> 4

operations = 4 - 3 = 1
```

The answer is `n - maxWindow`, where `maxWindow` is the largest number of distinct values in any interval of width `n`.

### Two-pointer window

Sort and deduplicate `nums`. For each left value, advance a right pointer while `unique[right] - unique[left] < n`. The right pointer never moves backward, so the scan takes $O(n)$ after sorting.

Complexity: Time $O(n \log n)$, Space $O(n)$.

### Binary search

After sorting and deduplicating, binary-search for the first value greater than `start + n - 1` for every possible start. The distance from the left index to that position is the number of values the interval can keep.

Complexity: Time $O(n \log n)$, Space $O(n)$.

### Java

```java []
package array;

import java.util.Arrays;

/**
 * <a href="https://leetcode.com/problems/minimum-number-of-operations-to-make-array-continuous/">LeetCode 2009</a>, medium.
 * A continuous array of length n contains n distinct consecutive values.
 * Both methods preserve the input array.
 */
public final class MinimumOperationsToMakeArrayContinuous {

    private MinimumOperationsToMakeArrayContinuous() {
    }

    /** Sort and deduplicate, then scan with a sliding window. O(n log n) time, O(n) extra space. */
    public static int minOperations(int[] nums) {
        int[] sorted = nums.clone();
        int uniqueCount = sortAndCompact(sorted);
        int longestWindow = 0;
        int right = 0;
        for (int left = 0; left < uniqueCount; left++) {
            long limit = (long) sorted[left] + nums.length - 1;
            while (right < uniqueCount && sorted[right] <= limit) {
                right++;
            }
            longestWindow = Math.max(longestWindow, right - left);
        }
        return nums.length - longestWindow;
    }

    /** Sort and deduplicate, then find each window's upper bound. O(n log n) time, O(n) extra space. */
    public static int minOperationsBinarySearch(int[] nums) {
        int[] sorted = nums.clone();
        int uniqueCount = sortAndCompact(sorted);
        int longestWindow = 0;
        for (int left = 0; left < uniqueCount; left++) {
            long limit = (long) sorted[left] + nums.length - 1;
            int low = left + 1;
            int high = uniqueCount;
            while (low < high) {
                int mid = low + (high - low) / 2;
                if (sorted[mid] <= limit) {
                    low = mid + 1;
                } else {
                    high = mid;
                }
            }
            longestWindow = Math.max(longestWindow, low - left);
        }
        return nums.length - longestWindow;
    }

    private static int sortAndCompact(int[] values) {
        Arrays.sort(values);
        int uniqueCount = 0;
        for (int value : values) {
            if (uniqueCount == 0 || values[uniqueCount - 1] != value) {
                values[uniqueCount++] = value;
            }
        }
        return uniqueCount;
    }
}
```

### Python

```python []
from bisect import bisect_left


class Solution:
    def minOperations(self, nums: list[int]) -> int:
        n = len(nums)
        unique_nums = sorted(set(nums))
        right = 0
        max_window = 0

        # Sorting costs O(n log n); the right pointer advances at most n times,
        # so the scan is O(n). The deduplicated list uses O(n) extra space.
        for left, start in enumerate(unique_nums):
            while right < len(unique_nums) and unique_nums[right] - start < n:
                right += 1
            max_window = max(max_window, right - left)

        return n - max_window


class Solution2:
    def minOperations(self, nums: list[int]) -> int:
        n = len(nums)
        unique_nums = sorted(set(nums))
        max_window = 0

        # Sorting plus n binary searches costs O(n log n); the unique list uses
        # O(n) extra space.
        for left, start in enumerate(unique_nums):
            right = bisect_left(unique_nums, start + n)
            max_window = max(max_window, right - left)

        return n - max_window
```

### C++

```cpp []
#ifndef LEETCODE_MINIMUMOPERATIONSTOMAKEARRAYCONTINUOUS_HPP
#define LEETCODE_MINIMUMOPERATIONSTOMAKEARRAYCONTINUOUS_HPP

#include <algorithm>
#include <vector>

// LeetCode 2009. Both methods take O(n log n) time and O(n) extra space.
class Solution {
    static std::vector<int> sortedUnique(const std::vector<int> &nums) {
        auto values = nums;
        std::sort(values.begin(), values.end());
        values.erase(std::unique(values.begin(), values.end()), values.end());
        return values;
    }

public:
    int minOperations(std::vector<int> &nums) {
        const int n = static_cast<int>(nums.size());
        const auto values = sortedUnique(nums);
        int bestKept = 0;
        auto right = values.begin();
        for (auto left = values.begin(); left != values.end(); ++left) {
            // The inclusive upper limit increases as the window moves right.
            const long long upper = static_cast<long long>(*left) + n - 1;
            while (right != values.end() && *right <= upper) {
                ++right;
            }
            bestKept = std::max(bestKept, static_cast<int>(right - left));
        }
        return n - bestKept;
    }

    int minOperationsBinarySearch(std::vector<int> &nums) {
        const int n = static_cast<int>(nums.size());
        const auto values = sortedUnique(nums);
        int bestKept = 0;
        for (auto left = values.begin(); left != values.end(); ++left) {
            const long long upper = static_cast<long long>(*left) + n - 1;
            const auto right = std::upper_bound(left, values.end(), upper);
            bestKept = std::max(bestKept, static_cast<int>(right - left));
        }
        return n - bestKept;
    }
};

#endif //LEETCODE_MINIMUMOPERATIONSTOMAKEARRAYCONTINUOUS_HPP
```

### Rust

```rust []
/// LeetCode 2009. Minimum Number of Operations to Make Array Continuous.
pub struct Solution;

impl Solution {
    // Sorting costs O(n log n), followed by an O(n) scan; extra space is O(n).
    pub fn min_operations(mut nums: Vec<i32>) -> i32 {
        let n = nums.len();
        nums.sort_unstable();
        nums.dedup();

        let mut right = 0;
        let mut max_kept = 0;
        for (left, &start) in nums.iter().enumerate() {
            let end = i64::from(start) + n as i64 - 1;
            while right < nums.len() && i64::from(nums[right]) <= end {
                right += 1;
            }
            max_kept = max_kept.max(right - left);
        }

        (n - max_kept) as i32
    }

    // Sorting and n binary searches take O(n log n) time; extra space is O(n).
    pub fn min_operations_binary_search(mut nums: Vec<i32>) -> i32 {
        let n = nums.len();
        nums.sort_unstable();
        nums.dedup();

        let mut max_kept = 0;
        for (left, &start) in nums.iter().enumerate() {
            let end = i64::from(start) + n as i64 - 1;
            let kept = nums[left..].partition_point(|&num| i64::from(num) <= end);
            max_kept = max_kept.max(kept);
        }

        (n - max_kept) as i32
    }
}
```
