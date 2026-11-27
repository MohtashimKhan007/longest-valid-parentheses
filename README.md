# Longest Valid Parentheses

This repository contains a C++ solution for finding the length of the longest valid (well-formed) parentheses substring using a stack.

## Problem Description
Given a string containing just the characters '(' and ')', find the length of the longest valid parentheses substring.

Constraints:
- 0 <= s.length <= 3 * 10^4
- s[i] is '(' or ')'

## Approach
1. We initialize a stack of integers and push -1 to serve as the base index.
2. We iterate through each character in the string:
   - If the character is '(', push its index onto the stack.
   - If the character is ')', pop the top element.
     - If the stack is empty, push the current index as the new base.
     - If the stack is not empty, calculate the length of the valid substring as `current_index - stack.top()` and update the maximum length.

## Complexity
- Time Complexity: O(n), where n is the length of the string.
- Space Complexity: O(n) for the stack.

## How to Compile and Run

```bash
g++ main.cpp -o main
./main
```
