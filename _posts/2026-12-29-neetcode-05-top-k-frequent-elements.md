---
title: "NeetCode #5: Top K Frequent Elements - Hash Maps and Frequency Counting"
date: 2026-12-29 12:00:00 +0100
categories: [NeetCode, Python]
tags: [Arrays, HashMap, Dictionary, FrequencyCounting, Algorithms, DataStructures, TimeComplexity]
toc: true
math: true
---
# Top K Frequent Elements

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements within the array.

The input may be unsorted. The answer is guaranteed to be **unique**.

You may return the output in **any order**.

**Example 1:**

```java
Input: nums = [1,2,2,3,3,3], k = 2

Output: [2,3]
```

**Example 2:**

```java
Input: nums = [7,7], k = 1

Output: [7]
```

**Constraints:**

- `1 <= nums.length <= 10^4`.
- `-1000 <= nums[i] <= 1000`
- `1 <= k <= number of distinct elements in nums`.

## My solution

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        storage = {}
        for n in nums:
            storage[n] = storage.get(n, 0) + 1
        res = []
        while len(res) < k:
            max_freq = 0
            max_num = None
            for exp in storage:
                if storage[exp] > max_freq: 
                    max_freq = storage[exp]
                    max_num = exp
            res.append(max_num)
            del storage[max_num]
        return res
```

## Analysis

| Operation | Complexity |
| --- | --- |
| Count frequencies | O(n) |
| Find maximum frequency | O(m) |
| Repeat k times | O(k × m) |
| **Total** | **O(n + k × m)** |
