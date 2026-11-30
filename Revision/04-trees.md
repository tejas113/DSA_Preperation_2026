# Trees — Revision Notes

## Tree node class

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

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

## Bottom-up DFS

- Bottom-up DFS is for questions where we have to **evaluate from the bottom** (children first, then the parent).
- Typical questions:
  - **height**
  - **balanced** tree
  - **max diameter**
  - **max sum**
  - **min sum**

### Example: Binary Tree Maximum Path Sum

```python
class Solution:
    def maxPathSum(self, root: TreeNode | None) -> int:
        self.max_sum = float('-inf')

        def dfs(node):
            if not node:
                return 0

            left_val = max(0, dfs(node.left))
            right_val = max(0, dfs(node.right))

            self.max_sum = max(self.max_sum, node.val + left_val + right_val)

            return node.val + max(left_val, right_val)

        dfs(root)
        return self.max_sum
```

- `self.max_sum = max(self.max_sum, node.val + left_val + right_val)` is what we **calculate at that node** (the answer if the path turns at this node).
- `return node.val + max(left_val, right_val)` is what we **pass back to the parent** (the node plus its better side only).

### Example: House Robber III (return two values)

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def rob(self, root: TreeNode | None) -> int:

        def dfs(node):
            
            if not node:
                return (0,0)

            leftPair = dfs(node.left) 
            rightPair = dfs(node.right)

            with_root = node.val + leftPair[1] + rightPair[1]

            without_root = max(leftPair) + max(rightPair)

            return (with_root,without_root)

        return max(dfs(root))
```

- Here the DFS returns **two values** (a pair) for each node: `(with_root, without_root)`.
- We get the two elements from the child call and **unpack** them: `leftPair[0]` / `leftPair[1]` (or `with_left, without_left = dfs(node.left)`).
- `with_root`: we rob this node, so we **cannot** rob its children. Take the `without` value of each child.
- `without_root`: we skip this node, so each child is free. Take the **best** (`max`) of each child's pair.
- The answer is the `max` of the root's pair.
