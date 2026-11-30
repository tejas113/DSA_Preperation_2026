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

**No matter what, in every tree problem there will be a base case like this, and then the other things come after it:**

```python
if not node:
    return ########    # depends on the question
```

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

## Path state DFS

- Path state DFS is for questions where we calculate the **sum, path or count from the top to the bottom**, and check whether it **satisfies a condition**.
- The state (the sum so far, the path so far) is carried **down** from the parent to the child.
- **Base case:** a leaf node is a node with no left child and no right child.

  ```python
  if not node.left and not node.right:
      # leaf node
  ```

### Example: Path Sum

```python
class Solution:
    def hasPathSum(self, root: Optional[TreeNode], targetSum: int) -> bool:

        def dfs(node: Optional[TreeNode], current_sum: int) -> bool:
            # Base Case 1: Empty node path yields False
            if not node:
                return False

            # Add current node's value to accumulated sum
            current_sum += node.val

            # Leaf Node Check: Verify target sum match at terminal node
            if not node.left and not node.right:
                return current_sum == targetSum

            # Recurse down left and right subtrees
            return dfs(node.left, current_sum) or dfs(node.right, current_sum)

        return dfs(root, 0)
```

- If the path reaches a **leaf node** without the sum matching `targetSum`, it returns `False`.
- **Bottom-up DFS:** the evaluation happens **after** the left and right calls return (children first, then the parent).
- **Path state DFS (here):** we **calculate first** (add the node's value to `current_sum`), pass it **down**, and then go back up with the result.

### Example: Sum Root to Leaf Numbers

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def sumNumbers(self, root: TreeNode | None) -> int:

        def dfs(node,curr_sum):

            if not node:
                return 0

            curr_sum = curr_sum * 10 + node.val

            if not node.left and not node.right:
                return curr_sum

            left_sub = dfs(node.left,curr_sum)
            right_sub = dfs(node.right,curr_sum)

            return left_sub + right_sub

        return dfs(root,0)
```

- **Main point: how we return the current sum back up the tree.** When we reach a **leaf**, the `curr_sum` is complete, so we `return curr_sum` there. That value goes back up to the parent.
- At each parent, `left_sub + right_sub` adds the results coming back from both sides.
- On the way down we build `curr_sum` (`curr_sum * 10 + node.val`); on the way up we collect the finished sums from the leaves.

### Example: Count Good Nodes (no return value)

```python
class Solution:
    def goodNodes(self, root: TreeNode) -> int:
        good_nodes = 0

        def dfs(node: Optional[TreeNode], max_value: int) -> None:
            nonlocal good_nodes
            if not node:
                return

            # Update the path max FIRST, then compare against the updated value
            max_value = max(max_value, node.val)

            if node.val >= max_value:
                good_nodes += 1

            dfs(node.left, max_value)
            dfs(node.right, max_value)

        dfs(root, float('-inf'))
        return good_nodes
```

- Here we are **not returning anything** from `dfs` (it is `-> None`). The question only asks for the **count**, so **updating the variable** (`good_nodes`) is enough.
- `nonlocal good_nodes` lets the inner function change the outer variable.
- The path state that goes down is `max_value` (the max on the path so far). Update it **first**, then compare the node against it.

## BFS level order traversal

### General template

```python
from collections import deque
from typing import Optional, List

class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> List[List[int]]:
        # Edge Case: Return empty list if tree is empty
        if not root:
            return []

        # Step 1: Initialize double-ended queue with root node
        queue = deque([root])
        result = []

        # Step 2: Process levels sequentially while queue is non-empty
        while queue:
            level_vals = []
            
            # Key Trick: Freeze current level size to process only nodes of this layer
            for _ in range(len(queue)):
                node = queue.popleft()
                level_vals.append(node.val)

                # Push children into queue for next level
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)

            # Store completed level snapshot
            result.append(level_vals)

        return result
```

- **Key trick:** `for _ in range(len(queue))` freezes the size of the current level, so we process only the nodes of this level.
- **Time:** O(n), every node is visited once.
- **Space:** O(n), because of the **max capacity of the queue** (the widest level can hold about half of the nodes).

### Example: Vertical Order Traversal

```python
from collections import defaultdict, deque
from typing import Optional, List

class Solution:
    def verticalTraversal(self, root: Optional[TreeNode]) -> List[List[int]]:
        if not root:
            return []

        nodes = defaultdict(list)
        queue = deque([(root, 0, 0)])  # (node, col, row)

        while queue:
            node, col, row = queue.popleft()
            nodes[col].append((row, node.val))

            if node.left:
                queue.append((node.left, col - 1, row + 1))
            if node.right:
                queue.append((node.right, col + 1, row + 1))

        ans = []
        # Process columns from leftmost to rightmost
        for col in sorted(nodes.keys()):
            # Sorting directly on (row, val) tuples:
            # Primary sort: row ascending (top to bottom)
            # Secondary sort: val ascending (smaller values first on tie)
            column_nodes = sorted(nodes[col])
            
            # Extract just the values
            ans.append([val for row, val in column_nodes])

        return ans
```

- Each queue item carries its position: `(node, col, row)`.
- Going **left**: `col - 1`. Going **right**: `col + 1`. Going down: `row + 1`.
- Group the nodes by column in a dictionary (`col -> [(row, val), ...]`).
- At the end, go through the columns from left to right (sorted), and sort each column by `(row, val)`: top to bottom first, and the smaller value first on a tie.

## Iterative traversal

### Inorder: recursive

```python
class Solution:
    def inorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
        res = []
        
        def dfs(node):
            if not node:
                return
            dfs(node.left)
            res.append(node.val)
            dfs(node.right)
            
        dfs(root)
        return res
```

### Inorder: iterative

```python
class Solution:
    def inorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
        res, stack = [], []
        cur = root
        
        while cur or stack:
            # Go as far left as possible
            while cur:
                stack.append(cur)
                cur = cur.left
            
            # Process node
            cur = stack.pop()
            res.append(cur.val)
            
            # Move to right subtree
            cur = cur.right
            
        return res
```

- Go as far **left** as possible, pushing every node on the stack.
- Pop a node, **process** it, then move to its **right** subtree.
- The stack replaces the recursion.

### Postorder: iterative

```python
class Solution:
    def postorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
        if not root:
            return []
            
        res, stack = [], [root]
        
        while stack:
            node = stack.pop()
            res.append(node.val)
            
            # Push left first so right is processed first
            if node.left:
                stack.append(node.left)
            if node.right:
                stack.append(node.right)
                
        # Reverse to transform (Root -> Right -> Left) into (Left -> Right -> Root)
        return res[::-1]
```

- The loop gives **Root, Right, Left**. Reversing the result gives **Left, Right, Root**, which is postorder.

## BST properties

### Example: Minimum Absolute Difference in BST

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def getMinimumDifference(self, root: Optional[TreeNode]) -> int:

        res = []
        stack = []
        cur = root
        min_diff = float('inf')

        while cur or stack:
            while cur:
                stack.append(cur)
                cur = cur.left

            cur = stack.pop()
            res.append(cur.val)
            cur = cur.right
        
        for i in range(1,len(res)):
            current_diff = res[i] - res[i-1]
            min_diff = min(min_diff,current_diff)

        return min_diff
```

- **BST property:** the **inorder** traversal of a BST gives the values in **sorted order**.
- So the smallest difference is always between two **neighbours** in that sorted list. We only compare `res[i]` with `res[i-1]`.

### Example: Delete Node in a BST

```python
from typing import Optional

class Solution:
    def deleteNode(self, root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
        if not root:
            return None

        if key < root.val:
            root.left = self.deleteNode(root.left, key)
        elif key > root.val:
            root.right = self.deleteNode(root.right, key)

        else:
            if not root.left:
                return root.right
            elif not root.right:
                return root.left

            curr = root.right
            while curr.left:
                curr = curr.left

            root.val = curr.val

            root.right = self.deleteNode(root.right, root.val)

        return root
```

- **Search:** `key` smaller than the node goes left, bigger goes right.
- **Found, 0 or 1 child:** return the other child (or `None`) to replace the node.
- **Found, 2 children:** find the **inorder successor** (the smallest node in the right subtree), copy its value into this node, then delete that successor from the right subtree.

## Lowest Common Ancestor

### Example: Lowest Common Ancestor of a BST

```python
class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':

        if p.val < root.val and q.val < root.val:
            return self.lowestCommonAncestor(root.left,p,q)

        elif p.val > root.val and q.val > root.val:
            return self.lowestCommonAncestor(root.right,p,q)

        else:
            return root
```

- Both `p` and `q` are **smaller** than the node: the answer is in the **left** subtree.
- Both are **bigger**: the answer is in the **right** subtree.
- Otherwise they are on different sides (or one of them is this node): this node is where the paths split, so it is the **lowest common ancestor**.

### Example: Lowest Common Ancestor of a Binary Tree

```python
class Solution:
    def lowestCommonAncestor(self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode') -> 'TreeNode':
        if not root or root == p or root == q:
            return root
            
        left_res = self.lowestCommonAncestor(root.left, p, q)
        right_res = self.lowestCommonAncestor(root.right, p, q)

        if left_res and right_res:
            return root

        return left_res if left_res else right_res
```

- **Base case:** an empty node, or the node is `p` or `q`: return it.
- It is a **bottom-up (postorder)** DFS: search the left and right subtrees first, then decide at the parent.
- `p` and `q` found in **separate** subtrees (both results are not `None`): the current node is the LCA.
- Both are in the **same** subtree: return the result that is not `None`.

## Construction and transforms

### Example: Convert Sorted Array to BST

```python
class Solution:
    def sortedArrayToBST(self, nums: List[int]) -> Optional[TreeNode]:
        if not nums:
            return None

        mid = len(nums) // 2

        root = TreeNode(nums[mid])
        root.left = self.sortedArrayToBST(nums[0:mid])
        root.right = self.sortedArrayToBST(nums[mid+1:])

        return root
```

- **Base case:** `if not nums: return None` (building the tree returns `None` for an empty piece).
- The **middle** element becomes the **root**.
- The left half builds the **left** subtree, and the right half builds the **right** subtree.
- Picking the middle each time keeps the tree **height balanced**.

### Example: Serialize and Deserialize Binary Tree

```python
class Codec:

    def serialize(self, root):
        vals = []

        def dfs(node):

            if not node:
                vals.append('N')
                return
            
            vals.append(str(node.val))
            dfs(node.left)
            dfs(node.right)
        dfs(root)
        return ",".join(vals)    


    def deserialize(self, data):
        vals = data.split(',')
        self.i = 0

        def dfs(vals):
            if vals[self.i] == "N":
                self.i += 1
                return None

            node = TreeNode(int(vals[self.i]))
            self.i += 1

            node.left = dfs(vals)
            node.right = dfs(vals)
            return node
        return dfs(vals)
```

- **Serialize:** preorder DFS (node, left, right). Write `N` for an empty child, and join everything with commas.
- **Deserialize:** split the string, then rebuild in the same preorder order. `self.i` is the position in the list.
- Read `N`: return `None` and move on. Otherwise make a node, then build its **left** subtree, then its **right** subtree.
- The `N` markers are what let the tree be rebuilt exactly.

## Trie

### Example: Design Add and Search Words

```python
class WordDictionary:

    def __init__(self):
        self.trie = {}

    def addWord(self, word: str) -> None:
        d = self.trie
        for char in word:
            if char not in d:
                d[char] = {}
            d = d[char]
        d['.'] = '.'

    def search(self, word: str) -> bool:
        def dfs(i, d):
            if i == len(word):
                return '.' in d

            char = word[i]

            if char != '.':
                if char in d:
                    return dfs(i + 1, d[char])
                return False
            else:
                for next_char in d:
                    if next_char != '.' and dfs(i + 1, d[next_char]):
                        return True
                return False

        return dfs(0, self.trie)
```

- The trie is a **dictionary of dictionaries**: each letter points to the dictionary of the next letters.
- **addWord:** walk down the letters, creating a dictionary when a letter is missing. At the end, put `'.'` as the **end-of-word marker**.
- **search:** go through the word with `dfs(i, d)`. At the end of the word (`i == len(word)`), the word exists only if the end marker `'.'` is in `d`.
- A normal letter: follow it if it is there, otherwise `False`.
- A `.` in the search word is a **wildcard**: try **every** next letter (skip the `'.'` end marker) and return `True` if any of them works.

### Generalized example: build a trie and search with wildcards

```python
from collections import defaultdict


def build_and_search(dictionary: list[str], query: str) -> bool:
    trie = {}

    def add_word(word: str) -> None:
        curr = trie
        for char in word:
            if char not in curr:
                curr[char] = {}
            curr = curr[char]
        curr["#"] = True

    for word in dictionary:
        add_word(word)

    def dfs(i: int, curr: dict) -> bool:
        if i == len(query):
            return "#" in curr

        char = query[i]

        if char != ".":
            if char in curr:
                return dfs(i + 1, curr[char])
            return False
        else:
            for next_char in curr:
                if next_char != "#" and dfs(i + 1, curr[next_char]):
                    return True
            return False

    return dfs(0, trie)
```

- Same idea as the example above, in one general function: build the trie from a list of words, then search a `query` that can have `.` wildcards.
- The end-of-word marker here is `"#"` (not `'.'`), so it can never be confused with the `.` wildcard.
