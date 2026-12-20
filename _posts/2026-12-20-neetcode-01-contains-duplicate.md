---
title: "NeetCode #1: Contains Duplicate - From Brute Force to Hash Maps"
categories: [NeetCode, Python]
tags: [Arrays, HashMap, Dictionary, Algorithms, DataStructures, TimeComplexity]
date: 2026-12-20 15:00:00 +0100
toc: true
math: true
---
# Contains duplicate

Given an integer array `nums`, return `true` if any value appears **more than once** in the array, otherwise return `false`.

**Example 1:**

```python
Input: nums = [1, 2, 3, 3]

Output: true
```

**Example 2:**

```python
Input: nums = [1, 2, 3, 4]

Output: false
```

**Constraints:**

- `0 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

## My first solution

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        for i in nums:
            c = 0 
            for j in nums:
                if i == j:
                    c+=1
                    if c >= 2: 
                        return True
        return False
```

### Analysis

It’s a kind of brute force solution by checking every element against every other element in the array. This is a $O(n^2)$ solution. 

## My second solution

```python
class Solution:
    def hasDuplicate(self, nums: List[int]) -> bool:
        storage = {}
        for int in nums: 
            if int not in storage:
                storage[int] = True
                #it refers to the dictionary entry whose key is that number, it records that the number has been seen
            else:
                return True
        return False
```

### Analysis

We need a dictionary here because getting values is much more efficient than looking for each values of a list. Here, the time complexity is $O(n)$ in average. 

## Learning

A python `dict` stores key-value pairs. Dict are useful for organizing data in a way that allows quick and easy access based on specific keys. In the case where i don’t know which value I can get into the dictionary, I can just simply put True. 

## Sources

1. https://python-course.eu/python-tutorial/dictionaries.php
