---
title: "NeetCode #4: Group Anagrams - Hash Maps and Sorting"
categories: [NeetCode, Python]
tags: [Arrays, HashMap, Dictionary, Sorting, Anagrams, Algorithms, DataStructures, TimeComplexity]
date: 2026-12-28 12:00:00 +0100
toc: true
math: true
---
# Group anagrams

Given an array of strings `strs`, group all *anagrams* together into sublists. You may return the output in **any order**.

An **anagram** is a string that contains the exact same characters as another string, but the order of the characters can be different.

**Example 1:**

```java
Input: strs = ["act","pots","tops","cat","stop","hat"]

Output: [["hat"],["act", "cat"],["stop", "pots", "tops"]]
```

**Example 2:**

```java
Input: strs = ["x"]

Output: [["x"]]
```

**Example 3:**

```java
Input: strs = [""]

Output: [[""]]
```

**Constraints:**

- `1 <= strs.length <= 10000`.
- `0 <= strs[i].length <= 100`
- `strs[i]` is made up of lowercase English letters.

## My Solutions

```python
class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        sto = {}
        for string in strs: 
            key = tuple(sorted(string))
            if key not in sto:
                sto[key] = []
            sto[key].append(string)
        return list(sto.values())
```

## Analysis

| Complexity | Result | Main reason |
| --- | --- | --- |
| **Time** | O(n × k log k) | Sorting each string |
| **Space** | O(n × k) | Storing sorted keys in the dictionary |

## Learnings

```python
sorted("eat") == sorted("tea")  # True
sorted("eat") == sorted("tan")  # False

sorted("eat")  # ['a', 'e', 't']
#Lists cannot be dictionary keys because they are mutable.
#Instead, convert the result into a tuple:
key = tuple(sorted(string))
```

A tuple is a Python data structure that stores multiple values in a specific order, just like a list. 

| Property | List | Tuple |
| --- | --- | --- |
| Syntax | `[1, 2, 3]` | `(1, 2, 3)` |
| Ordered | ✅ | ✅ |
| Allows duplicates | ✅ | ✅ |
| Mutable | ✅ | ❌ |
| Can be a dictionary key | ❌ | ✅* |

Moreover: 

```python
sto.get(sorted(string), 0)
#This only retrieves a value. It doesn't modify your dictionary.
#Instead: 
if key not in sto:
    sto[key] = []

sto[key].append(string)
```

## What is the optimal solution?

```python
class Solution:
    def groupAnagrams(self, strs: List[str]) -> List[List[str]]:
        groups = defaultdict(list)
        for s in strs:
            st = tuple(sorted(s))
            groups[st].append(s)
        return list(groups.values())
```
