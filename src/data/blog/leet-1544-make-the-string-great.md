---
author: JZ
pubDatetime: 2026-12-08T19:39:37Z
modDatetime: 2026-12-08T19:39:37Z
title: LeetCode 1544 Make The String Great
featured: true
tags:
  - a-stack
  - a-string
description: "Use a stack to remove adjacent letters with opposite cases in LeetCode 1544, in O(n) time and O(n) space."
---

## Table of contents

## Description

Question Links: [LeetCode 1544](https://leetcode.com/problems/make-the-string-great/description/)

A string is **good** if there are no two adjacent characters that are the same letter with different cases. Given a string `s` of English uppercase and lowercase letters, return the string after repeatedly removing every adjacent opposite-case pair.

```
Example 1:

Input: s = "leEeetcode"
Output: "leetcode"
Explanation: Remove the adjacent "E" and "e". No more opposite-case neighbors remain.

Example 2:

Input: s = "abBAcC"
Output: ""
Explanation: Removing "bB" makes "aA" adjacent; removing pairs continues until the string is empty.

Example 3:

Input: s = "s"
Output: "s"
```

**Constraints:**

- $1 \leq \text{s.length} \leq 100$
- `s` contains only English uppercase and lowercase letters.

## Solution

### Idea

Read the string from left to right and keep the reduced prefix in a stack. The prefix is already good, so a new letter can only form a bad pair with the stack's top. If the two letters are the same letter in opposite cases, pop the top; otherwise, push the new letter.

Popping may expose a new pair for the next input character to remove. The stack handles this naturally because it always represents the fully reduced prefix so far.

```
s = "abBAcC"

read 'a'  stack: [a]
read 'b'  stack: [a, b]
read 'B'  b and B cancel  stack: [a]
read 'A'  a and A cancel  stack: []
read 'c'  stack: [c]
read 'C'  c and C cancel  stack: []

result: ""
```

Each letter is pushed once and can be popped at most once, so the total time is $O(n)$. The stack stores at most `n` letters.

Complexity: Time $O(n)$, Space $O(n)$.

### Java

```java []
// See algorithm-java/src/main/java/string/MakeTheStringGreat.java.
public static String makeGood(String s) {
    int caseDifference = 'a' - 'A';
    StringBuilder stack = new StringBuilder(s.length());
    for (int i = 0; i < s.length(); i++) {
        char current = s.charAt(i);
        int top = stack.length() - 1;
        if (top >= 0 && Math.abs(stack.charAt(top) - current) == caseDifference) {
            stack.setLength(top);
        } else {
            stack.append(current);
        }
    }
    return stack.toString();
}
```

### Python

```python []
class Solution:
    def makeGood(self, s: str) -> str:
        stack: list[str] = []
        for char in s:  # O(n): each character is pushed once and popped at most once
            if stack and abs(ord(stack[-1]) - ord(char)) == 32:
                stack.pop()
            else:
                stack.append(char)
        return "".join(stack)  # Time O(n), Space O(n)
```

### C++

```cpp []
#include <cctype>
#include <string>

class Solution1544 {
public:
    // O(n) time and O(n) space for the string used as a stack.
    std::string makeGood(std::string s) {
        std::string result;
        result.reserve(s.size());
        for (char character : s) {
            if (!result.empty() && result.back() != character &&
                std::tolower(static_cast<unsigned char>(result.back())) ==
                    std::tolower(static_cast<unsigned char>(character))) {
                result.pop_back();
            } else {
                result.push_back(character);
            }
        }
        return result;
    }
};
```

### Rust

```rust []
pub struct Solution;

impl Solution {
    /// O(n) time and O(n) space, where n is the number of letters.
    pub fn make_good(s: String) -> String {
        let mut stack = Vec::<char>::new();

        for letter in s.chars() {
            if stack
                .last()
                .is_some_and(|&top| top != letter && top.eq_ignore_ascii_case(&letter))
            {
                stack.pop();
            } else {
                stack.push(letter);
            }
        }

        stack.into_iter().collect()
    }
}
```
