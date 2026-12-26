---
title: "NeetCode #3: Two Sum - From Brute Force to Hash Maps"
categories: [NeetCode, Python]
tags: [Arrays, HashMap, Dictionary, Algorithms, DataStructures, TimeComplexity, TwoSum]
date: 2026-12-26 12:00:00 +0200
toc: true
math: true
---
# Two Sum

Given an array of integers `nums` and an integer `target`, return the indices `i` and `j` such that `nums[i] + nums[j] == target` and `i != j`.

You may assume that *every* input has exactly one pair of indices `i` and `j` that satisfy the condition.

Return the answer with the smaller index first.

**Example 1:**

```java
Input:
nums = [3,4,5,6], target = 7

Output: [0,1]
```

Explanation: `nums[0] + nums[1] == 7`, so we return `[0, 1]`.

**Example 2:**

```java
Input: nums = [4,5,6], target = 10

Output: [0,2]
```

**Example 3:**

```java
Input: nums = [5,5], target = 10

Output: [0,1]
```

**Constraints:**

- `2 <= nums.length <= 10,000`
- `-10,000,000 <= nums[i] <= 10,000,000`
- `-10,000,000 <= target <= 10,000,000`
- **Only one valid answer exists.**

## My solutions

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        n = len(nums)
        for i in range(n): 
            for j in range(n):
                if nums[i] + nums[j] == target: 
                    return [i, j]
```

## Analysis1

This is the brute force solution. The time complexity is $O(n^2)$ where n is the length of the nums list. 

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        storage = {}
        for i, n in enumerate(nums):
            diff = target - n
            if diff in storage: 
                return [storage[diff], i]
            storage[n] = i
```

## Analysis2

**What is enumerate?** 

- `i` represents the index (position in the list).
- `n` represents the value at that index.

The time complexity is $O(n)$ and the space complexity is $O(n)$.
