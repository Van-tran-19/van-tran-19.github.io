---
title: "NeetCode #7: Product of Array Except Self - Prefix and Suffix Products"
date: 2026-01-01 17:00:00 +0100
categories: [NeetCode, Python]
tags: [Arrays, PrefixSum, PrefixProduct, SuffixProduct, Algorithms, DataStructures, TimeComplexity]
toc: true
math: true
---
# Products of Array Except Self

Given an integer array `nums`, return an array `output` where `output[i]` is the product of all the elements of `nums` except `nums[i]`.

Each product is **guaranteed** to fit in a **32-bit** integer.

Follow-up: Could you solve it in O(n)*O*(*n*) time without using the division operation?

**Example 1:**

```java
Input: nums = [1,2,4,6]

Output: [48,24,12,8]
```

**Example 2:**

```java
Input: nums = [-1,0,1,2,3]

Output: [0,-6,0,0,0]
```

**Constraints:**

- `2 <= nums.length <= 100,000`
- `-30 <= nums[i] <= 30`
- The product of any prefix or suffix of `nums` is **guaranteed** to fit in a **32-bit** integer.

## My solutions

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        list = []
        product = 1
        for int in nums:
            product *= int
        for int in nums:
            list.append(product/int)
        return list 
```

It doesn’t work and I know it because it doesn’t consider the division for 0. It’s a solution only if they have no 0 into the list nums. 

```python
class Solution:
    def productExceptSelf(self, nums: List[int]) -> List[int]:
        result = []
        prefix = []
        postfix = []
        product_prefix = 1
        poduct_postfix = 1

        for n in nums:
            prefix.append(product_prefix)
            product_prefix *= n
        
        for n in nums[::-1]:
            postfix.append(poduct_postfix)
            poduct_postfix *= n
        postfix.reverse()
        
        for i in range(len(nums)):
            result.append(prefix[i]*postfix[i])
        return result
```

Time complexity: `O(n)` and space complexity : `O(n)` where n is the length of nums. 

## Learnings

**How to reverse a list?** 

```python
list[::-1]
```

**Why append() before multiplying?** 

We append first, then multiply so the current element is excluded.
