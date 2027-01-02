<!--
.. title: Python f-strings and leetcode problems
.. slug: python-f-strings-and-leetcode-problems
.. date: 2026-07-16 00:30:53 UTC+00:00
.. tags: 
.. category:
.. link:
.. description:
.. type: text
-->

There are many python features that are often overlooked when writing new
python programs. I thought the best illustration of those features could be
shared with leetcode problems that lend themselves to those features.

If I am given a problem in the interview setup, I will focus on solving the
problem than illustrating the feature. 

This post is more illustrating Python features.

**f-strings**

In this, [Find Duplicate Subtrees](https://leetcode.com/problems/find-duplicate-subtrees/description/), the inner function `dfs` is recursively called inside the `f-string`
It illustrates f-string supports nested function calls.

```python
class Solution:
    def findDuplicateSubtrees(self, root: Optional[TreeNode]) -> List[Optional[TreeNode]]:
        cnt = collections.defaultdict(int)
        res = []

        def dfs(node):
            if not node:
                return ""

            representation = f"({dfs(node.left)}){node.val}({dfs(node.right)})"
            
            cnt[representation] += 1

            if cnt[representation] == 2:
                res.append(node)

            return representation
            
        
        dfs(root)

        return res
```

And in this, [Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/), a python
list-comprehension is used with the value as f-string to encode the list.

```python
class Codec:
    def encode(self, strs: List[str]) -> str:
        return "".join(f"{len(word)}#{word}" for word in strs)

    def decode(self, s: str) -> List[str]:
        words = []
        i = 0
        while i < len(s):
            j = I
            while s[j] != "#":
                j += 1
            size = int(s[i:j])
            words.append(s[j + 1 : j + 1 + size])
            i = j + 1 + size
        return words

```

**Ellipsis**

You can use three-dots `...` , the`Ellipsis` constant in Python, as a placeholder
Like in this [Strategy Pattern](https://neetcode.io/problems/strategy/history?submissionIndex=0)
example, the apply method is a stub method that will be implemented by the
concrete classes.

```

class PersonFilter(Protocol):
    def apply(self, person: Person) -> bool:
        ...
```

**Dataclass**

If you are instantiating a class, which is often done in many leetcode
problems, you can use dataclass instead of defining the `__init__` method.

```
from dataclasses import dataclass

@dataclass
class DataClassCard:
    rank: str
    suit: str
```

**match statement**

Instead of using `if-elif` statements, using match statement is more readable.
That are features of match-case, like evaluating against an expression that we
might use. But once we start using match-case statements, we will find the
naturally explore cases where the feature leads us to concise writing of the
conditional statement.

This [Contiguous Array](https://leetcode.com/problems/contiguous-array/description/) problem is
a simple example of using match-case statement instead of if-elif.


```
class Solution:
    def findMaxLength(self, nums: List[int]) -> int:
        count = 0
        prefix = dict()
        prefix[0] = -1
        result = 0
        for idx in range(len(nums)):
            match nums[idx]:
                case 0:
                    count -= 1
                case 1:
                    count += 1
            
            if count not in prefix:
                prefix[count] = idx
            else:
                result = max(result, idx - prefix[count])
        
        return result
```

**setdefault**

The dictionary method, `setdefault` assigns if the value is not present, or returns if the value is present.
I am not entirely certain, but I find writing those conditions explicitly better than than using `setdefalt`

Here is the [[212. Word Search II](https://leetcode.com/problems/word-search-ii/)](https://leetcode.com/problems/word-search-ii/),
build_trie using *setdefault* method 
```
def build_trie(self, words):
    trie = {}
    for word in words:
        node = trie
        for ch in word:
            node = node.setdefault(ch, {})
        node["$"] = word
    return trie
```

One that is not building the trie explicitly.


```
        def build_trie():
            trie = {}
            for word in words:
                sub_trie = trie
                for ch in word:
                    if ch not in sub_trie:
                        sub_trie[ch] = {}
                    sub_trie = sub_trie[ch]
                sub_trie["$"] = word
            return trie
```

**functools.cache**

And caching the return value from a function is such a useful feature, that
wrapping the function with `functools.cache` gets our caching needs quickly for
many problems.

Here is the [[935. Knight Dialer](https://leetcode.com/problems/knight-dialer/)](https://leetcode.com/problems/knight-dialer/)
using the cache against the dp call.

```python
from functools import cache

class Solution:
    def knightDialer(self, n: int) -> int:
        MOD = 10**9 + 7
        # jumps[d] = digits reachable from digit d
        jumps = [[4, 6], [6, 8], [7, 9], [4, 8], [3, 9, 0],
                 [], [1, 7, 0], [2, 6], [1, 3], [2, 4]]

        @cache
        def dp(remaining, square):
            if remaining == 1:
                return 1                       # last digit placed
            return sum(dp(remaining - 1, nxt) for nxt in jumps[square]) % MOD

        return sum(dp(n, square) for square in range(10)) % MOD
```


