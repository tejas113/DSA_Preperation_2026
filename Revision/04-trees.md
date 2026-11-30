# Trees — Revision Notes

## Complexity (important)

- For **recursive** tree solutions, the time complexity is mostly **O(n)** (each node is visited once).
- The space complexity is mostly **O(h)**, where `h` is the height of the tree (the recursion stack).
- If there are **two trees** being compared, like checking whether one is a **subtree** of the other (Subtree of Another Tree):
  - **Time:** **O(n1 · n2)**. For each node of the first tree, we may compare it against the whole second tree.
  - **Space:** **O(h1 + h2)**. The recursion stack of the first tree, plus the stack of the comparison.

## Base case in trees

The base case depends on what the question asks.

**1. Sum of values (or a count):** return `0`.

```python
if not node:
    return 0
```

**2. True / False question:** return `True` or `False`, based on the situation.

```python
if not node:
    return True    # or False, based on the situation
```

- Return `True` when the question is "is everything OK?" and an empty tree counts as OK. Examples: Valid BST, Balanced, Symmetric.
- Return `False` when the question is "does something exist?" and an empty tree has nothing. Example: Has Path Sum.

**3. Tree restructuring** (changing or building the tree): return `None`.

```python
if not node:
    return None
```

## Quick overview

### Same Tree (two trees at once)

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:

        if not p and not q:
            return True

        if not p or not q:
            return False

        if p.val != q.val:
            return False

        return self.isSameTree(p.left,q.left) and self.isSameTree(p.right,q.right)
```

- Both nodes are `None`: `True`. Only one is `None`: `False`.
- Values are different: `False`.
- Otherwise, the left sides must match **and** the right sides must match.
