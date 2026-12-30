---
title: "NeetCode #6: Encode and Decode Strings - String Manipulation and Two Pointers"
date: 2026-12-30 12:00:00 +0100
categories: [NeetCode, Python]
tags: [Strings, Encoding, Decoding, TwoPointers, StringManipulation, Algorithms, DataStructures, TimeComplexity]
toc: true
math: true
---
# Encode and Decode Strings

Design an algorithm to encode **a list of strings** to **a string**. The **encoded string** is then sent over the network and is **decoded** back to the **original list** of strings.

**Machine 1 (sender)** has the function:

```java
String encode(List<String> strs) {
    // ... your code
    return encoded_string;
}
```

**Machine 2 (receiver)** has the function:

```java
List<String> decode(String encoded_string) {
    // ... your code
    return decoded_strs;
}
```

So **Machine 1** does:

```java
String encoded_string = encode(strs);
```

and **Machine 2** does:

```java
List<String> decoded_strs = decode(encoded_string);
```

`decoded_strs` in Machine 2 should be the **same** as the input `strs` in Machine 1.

Implement the `encode` and `decode` methods.

**Example 1:**

```java
Input: strs = ["Hello","World"]

Output: ["Hello","World"]
```

**Explanation:** One possible encoding is `"5#Hello5#World"`, where each length tells the receiver how many characters to read after `#`. Any format that recovers the original list is valid.

**Example 2:**

```java
Input: strs = [""]

Output: [""]
```

**Constraints:**

- `0 <= strs.length < 100`
- `0 <= strs[i].length < 200`
- `strs[i]` contains any possible characters out of `256` valid ASCII characters.

## My Solution

```python
class Solution:

    def encode(self, strs: List[str]) -> str:
        res = []
        for string in strs:
            res.append(str(len(string)) + "#" + string)
        return "".join(res)

    def decode(self, s: str) -> List[str]:
        res = []
        i = 0
        while i < len(s):
            j = i
            while s[j] != "#":
                j += 1
            length = int(s[i:j])
            string = s[j + 1 : j + 1 + length]
            res.append(string)
            i = j + 1 + length
        return res
```

## Learning

To append multiple things in a list, I must use `+` inside the `append` function and don’t forget `str()` if I want to convert a integer into a string. 

In order to return characters from a list without the quotes, I must use: `“”.join(the list)` . 

## Analysis

### Encode

**Time Complexity: `O(n+m)`** 

- Loop through `n` strings: `O(n)`.
- Concatenate the characters: `O(m)`.
- Join all encoded strings: `O(n+m)`.

**Space Complexity: `O(n+m)`**

- `res` stores `n` encoded strings.
- The returned string contains all original characters plus length prefixes and separators.

### Decode

**Time Complexity and Space complexity: `O(N)`**
