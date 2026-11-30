# Backtracking — Revision Notes

## Subsets

### Example: Subsets II (with duplicates)

```python
class Solution:
    def subsetsWithDup(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        res = []
        path = []
        n = len(nums)

        def backtrack(start: int) -> None:
            res.append(path.copy())

            for j in range(start, n):
                if j > start and nums[j] == nums[j - 1]:
                    continue

                path.append(nums[j])
                backtrack(j + 1)
                path.pop()

        backtrack(0)
        return res
```

- `path` is the subset being built. `res.append(path.copy())` saves a copy of it at **every** call, because every path is a valid subset.
- For each choice: **add** it to `path`, go deeper with `backtrack(j + 1)`, then **remove** it with `path.pop()` (undo).
- **Sort first**, so equal numbers sit next to each other.
- **Skip duplicates:** `if j > start and nums[j] == nums[j - 1]: continue`. At the same level, do not pick the same value twice.

## Permutations

### Example: Permutations II (with duplicates)

```python
class Solution:
    def permuteUnique(self, nums: list[int]) -> list[list[int]]:
        res = []
        n = len(nums)
        nums.sort()

        visited = [False] * n
        
        def bt_dfs(path: list[int]):
            if len(path) == n:
                res.append(path.copy())
                return

            for i in range(n):
                if visited[i]:
                    continue

                if i > 0 and nums[i] == nums[i - 1] and not visited[i - 1]:
                    continue
                
                visited[i] = True
                path.append(nums[i])

                bt_dfs(path)

                path.pop()
                visited[i] = False

        bt_dfs([])
        return res
```

- **Base case:** when `len(path) == n`, a full permutation is done. Save a copy and return.
- Every call loops over **all** the indexes (not from `start`, like in subsets), because the order matters.
- `visited[i]` skips the elements already used in the current path.
- **Sort first**, then skip duplicates at the same level: `i > 0 and nums[i] == nums[i - 1] and not visited[i - 1]`.
- **Make choice** (mark visited, append), **recurse**, then **backtrack** (pop, unmark).

## Combination Sum

### Example: Combination Sum II

```python
class Solution:
    def combinationSum2(self, candidates: list[int], target: int) -> list[list[int]]:
        res = []
        candidates.sort()

        def bt_dfs(start,path):

            if sum(path) == target:
                res.append(path.copy())
                return

            if sum(path) > target:
                return

            for i in range(start,len(candidates)):

                if i > start and candidates[i] == candidates[i-1]:
                    continue

                path.append(candidates[i])
                bt_dfs(i+1,path)
                path.pop()

        bt_dfs(0,[])
        return res
```

- **Base case 1:** `sum(path) == target`: save a copy of the path and return.
- **Base case 2:** `sum(path) > target`: too big, stop this branch.
- Loop from `start`, and recurse with `i + 1`, so each number is used **at most once**.
- **Sort first**, then skip duplicates at the same level: `i > start and candidates[i] == candidates[i-1]`.

## Palindrome Partitioning

### Example: Palindrome Partitioning

```python
class Solution:
    def partition(self, s: str) -> list[list[str]]:

        n = len(s)
        res = []

        def backtrack(start,path):

            if start == n:
                res.append(path.copy())
                return 

            for end in range(start+1,n+1):

                string = s[start:end]

                if string == string[::-1]:
                    path.append(string)
                    backtrack(end,path)
                    path.pop()

        backtrack(0,[])
        return res
```

- **Base case:** `start == n`: the whole string is cut into pieces, so save a copy of the path.
- For each `end`, take the piece `s[start:end]`.
- Only if the piece is a **palindrome** (`string == string[::-1]`): add it, continue from `end`, then remove it (backtrack).
- If the piece is not a palindrome, skip it and try a longer piece.

## Word Break

### Example: Word Break II

```python
class Solution:
    def wordBreak(self, s: str, wordDict: list[str]) -> list[str]:
        res = []
        path = []
        word_set = set(wordDict)
        n = len(s)

        def backtrack(start: int) -> None:
            if start == n:
                res.append(" ".join(path))
                return

            for end in range(start + 1, n + 1):
                sub = s[start:end]
                if sub in word_set:
                    path.append(sub)
                    backtrack(end)
                    path.pop()

        backtrack(0)
        return res
```

- Put the words in a **set** so checking a piece is fast.
- **Base case:** `start == n`: the whole string is used, so join the words in `path` with spaces and save the sentence.
- For each `end`, take the piece `s[start:end]`. Only if it is **in the word set**: add it, continue from `end`, then remove it (backtrack).
- Same shape as Palindrome Partitioning. The only change is the check: "is a palindrome" becomes "is in the word set".

## Base case for string input

Basically, when the input is a **string** (word), the base case is:

```python
if start == len(s):
    return #########
```

- `start == len(s)` means we have used the whole string.
- What we return (or save) there depends on the question. In the examples above, we save a copy of `path` (Palindrome Partitioning) or the joined sentence (Word Break II).

## Word Search (grid)

### Example: Word Search

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        rows, columns = len(board), len(board[0])
        visited = set()

        def dfs(r, c, i):
            if i == len(word):
                return True

            if not (0 <= r < rows and 0 <= c < columns) or board[r][c] != word[i] or (r, c) in visited:
                return False

            visited.add((r, c))

            found = (
                dfs(r + 1, c, i + 1) or 
                dfs(r - 1, c, i + 1) or 
                dfs(r, c + 1, i + 1) or 
                dfs(r, c - 1, i + 1)
            )

            visited.remove((r, c))

            return found

        for r in range(rows):
            for c in range(columns):
                if dfs(r, c, 0):
                    return True

        return False
```

- **Base case:** `i == len(word)`: all the characters are matched, so return `True`.
- **Guard:** return `False` if the cell is out of bounds, the character does not match `word[i]`, or the cell is already in `visited`.
- **Choice:** mark the cell as visited, then try the 4 neighbours with `i + 1`.
- **Backtrack:** remove the cell from `visited` before returning, so other paths can use it.
- Start the DFS from **every** cell of the board.

## N-Queens

### Example: N-Queens II (count the solutions)

```python
class Solution:
    def totalNQueens(self, n: int) -> int:
        col = set()
        posDiag = set()  # Tracks (r + c) anti-diagonals /
        negDiag = set()  # Tracks (r - c) main diagonals \

        res = 0

        def backtrack(r: int):
            nonlocal res
            # Base Case: All N queens successfully placed
            if r == n:
                res += 1
                return

            for c in range(n):
                # Constraint Check: Column or Diagonals already under attack
                if c in col or (r + c) in posDiag or (r - c) in negDiag:
                    continue

                # Choice: Place Queen and record attacked lines
                col.add(c)
                posDiag.add(r + c)
                negDiag.add(r - c)

                # Recurse to next row
                backtrack(r + 1)

                # Backtrack: Revert state
                col.remove(c)
                posDiag.remove(r + c)
                negDiag.remove(r - c)

        backtrack(0)
        return res
```

- Place **one queen per row**, so the rows never clash. Go row by row with `backtrack(r)`.
- Three sets track what is already attacked: the **column** `c`, the **anti-diagonal** `r + c`, and the **main diagonal** `r - c`. All the cells on the same diagonal share the same value.
- **Base case:** `r == n`: all the queens are placed, so add 1 to the count.
- For each column: skip it if it is attacked. Otherwise place the queen (add to the 3 sets), go to the next row, then undo it (remove from the 3 sets).
- This version only counts the solutions, so nothing is returned from `backtrack`. The variable `res` is updated (`nonlocal`).

## Letter Combinations

### Example: Letter Combinations of a Phone Number

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        res = []
        path = []

        digitToChar = {
            "2": "abc",
            "3": "def",
            "4": "ghi",
            "5": "jkl",
            "6": "mno",
            "7": "pqrs",
            "8": "tuv",
            "9": "wxyz",
        }

        def backtrack(start: int) -> None:
            if len(path) == len(digits):
                res.append("".join(path))
                return

            for char in digitToChar[digits[start]]:
                path.append(char)
                backtrack(start + 1)
                path.pop()

        backtrack(0)
        return res
```

- **Edge case:** empty `digits` returns `[]`.
- **Base case:** `len(path) == len(digits)`: one letter is chosen for every digit, so join the letters and save the combination.
- At each position, loop over the letters of **that digit only** (`digitToChar[digits[start]]`), then move to the next digit with `start + 1`.
- Each step is the usual: add the letter, recurse, then remove it (backtrack).

### The two base conditions (choose accordingly)

The base condition mostly has **two options**. Choose according to the question:

**Option 1: `start == len(s)`**

- **Scenario (Palindrome Partitioning, `s = "aab"`):** we cut the string into pieces, and the pieces can have **different lengths**.
  - `start = 0`: take `"a"`, so `start = 1`. Take `"a"`, so `start = 2`. Take `"b"`, so `start = 3`.
  - `start == 3 == len(s)`: the whole string is used, so `["a", "a", "b"]` is a finished answer.
  - Another branch: take `"aa"` (`start` jumps from 0 to 2), then `"b"` (`start = 3`). This is `["aa", "b"]`.
- Use it when we **walk through the string with an index** and need to **use all of it** (Palindrome Partitioning, Word Break II).

**Option 2: `len(path) == len(s)`**

- **Scenario (Letter Combinations, `digits = "23"`):** we pick **exactly one letter for every digit**.
  - `path = ["a"]` (length 1), then `path = ["a", "d"]` (length 2).
  - `len(path) == 2 == len(digits)`: every digit has a letter, so `"ad"` is a finished answer.
- Use it when the answer has a **fixed length** (one item for each position) and we are building it by adding **one item at a time** (Letter Combinations, Permutations, where it is `len(path) == n`).

**How to choose:** if you move an index that jumps by different amounts (cutting pieces), use `start == len(s)`. If you add one item per step until the answer is full, use `len(path) == len(s)`.

## Time and space complexities

- **Extra space** = the recursion stack plus `path` (and sets or `used[]`). It does **not** count the results.
- **Output space** = the space needed to **store the results** (the answers we return).

| Pattern | Tree shape | Time | Extra space | Output space (results) | Notes |
| --- | --- | --- | --- | --- | --- |
| Subsets (take / skip) | 2^n leaves | O(n · 2^n) | O(n) | O(n · 2^n) | 2^n answers, each copied at up to n |
| Subsets with duplicates (sorted, skip equal siblings) | at most 2^n | O(n · 2^n) (+ O(n log n) sort) | O(n) | at most O(n · 2^n) | fewer subsets when values repeat |
| Combinations of size k | C(n, k) leaves | O(k · C(n, k)) | O(k) | O(k · C(n, k)) | the feasibility bound avoids dead ends; the binary version is O(2^n) |
| Permutations with num in path | n! leaves | O(n² · n!) | O(n) | O(n · n!) | the in path scan is O(n) |
| Permutations with used[] | n! leaves | O(n · n!) | O(n) | O(n · n!) | an O(1) check; each result copied at n |
| Permutations with duplicates | at most n! | O(n · n!) (+ sort) | O(n) | at most O(n · n!) | fewer results with repeats |
| Combination Sum (reuse) | depth T / M (target over the smallest candidate), up to N children | O(N^(T/M)) loose bound | O(T / M) | (number of combinations) × O(T / M) | passing remaining instead of sum(path) removes an extra factor |
| Combination Sum II (no reuse) | 2^N | O(N · 2^N) | O(N) | at most O(N · 2^N) | sorting adds O(N log N) |
| Palindrome Partitioning | up to 2^(n-1) cuts | O(n · 2^n) | O(n) | O(n · 2^n) | a palindrome test per piece costs up to n; DP precomputation makes it O(1) |
| Restore IP Addresses | depth 4, ≤ 3 children | O(1) (≤ 81 paths) | O(1) | O(1) | the length is capped at 12 |
| Word Break II (no memo) | up to 2^(n-1) sentences | O(n · 2^n) | O(n + W) | O(n · 2^n) | dead-end branches are re-explored; memo on start fixes that |
| Word Search | M·N starts, then ≤ 3 branches per step, depth L | O(M · N · 3^L) | O(L) | O(1) (just True / False) | the 4th neighbour is where you came from |
| N-Queens (list boards) | about n!, cut by diagonals | O(n!) (+ O(n²) per solution to copy) | O(n²) board + O(n) sets | O(n² · number of solutions) | each solution is an n × n board |
| N-Queens II (count) | the same | O(n!) | O(n) | O(1) (just a count) | no board copy; bitmask is about the same count of nodes but with a much smaller constant |
| Letter Combinations | ≤ 4^n leaves | O(n · 4^n) | O(n) | O(n · 4^n) | the digits 7 and 9 have 4 letters; each string costs n to build |
| Generate Parentheses | Catalan(n) leaves | O(4^n / √n) | O(n) | O(4^n / √n) | only valid prefixes are ever built |

- If the question only asks for a **count** or **True / False**, the output space is **O(1)**.
- If the question asks to **list all the answers**, the output space is usually the **biggest cost**, and it is the same size as the time.
