---
title: "NeetCode #2: Valid Anagram - Solving with Python Dictionaries"
categories: [NeetCode, Python]
tags: [Strings, HashMap, Dictionary, Algorithms, DataStructures, TimeComplexity]
date: 2026-12-24 17:00:00 +0200
toc: true
math: true
---
# Valid Anagram

Given two strings `s` and `t`, return `true` if the two strings are anagrams of each other, otherwise return `false`.

Two strings are **anagrams** if they contain the same characters, with each character appearing the same number of times, regardless of order.

**Example 1:**

```java
Input: s = "racecar", t = "carrace"

Output: true
```

**Example 2:**

```java
Input: s = "jar", t = "jam"

Output: false
```

**Example 3:**

```java
Input: s = "x", t = "x"

Output: true
```

**Constraints:**

- `1 <= s.length, t.length <= 5 * 10^4`
- `s` and `t` consist of lowercase English letters.

## Learnings

To count how many times each character appears, instead of using `storage[i] +=1` which leads to an error, `storage[i] = storage.get(i, 0) + 1` . 

## My solutions

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        storage1 = {}
        storage2 = {}
        for i in s: 
            storage1[i] = storage1.get(i, 0) + 1
        for j in t:
            storage2[j] = storage2.get(j, 0) + 1
        return storage1 == storage2
```

## Analysis

The solution has optimal $O(n+m)$ time complexity where n and m are the string lengths.
