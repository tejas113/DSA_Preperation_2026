# Binary Search — Revision Notes

## Binary search on sorted sequences

### Example: Find First and Last Position of Element in Sorted Array

```python
class Solution:
    def searchRange(self, nums: list[int], target: int) -> list[int]:
        

        def findBound(isFirst):
            n = len(nums)
            left = 0
            right = n - 1
            bound = -1

            while left <= right:
                mid = left + (right - left) // 2

                if target == nums[mid]:
                    bound = mid
                    if isFirst:
                        right = mid - 1
                    else:
                        left = mid + 1
                elif nums[mid] < target:
                    left = mid + 1
                else:
                    right = mid - 1
            return bound

        firstBound = findBound(isFirst = True)
        secondBound = findBound(isFirst = False)

        return [firstBound,secondBound]
```

- Run the binary search **twice**: once for the **first** position and once for the **last** position of `target`.
- When `nums[mid] == target`, **save** `mid` as the answer so far (`bound = mid`), but **keep searching**:
  - first position: go **left** (`right = mid - 1`).
  - last position: go **right** (`left = mid + 1`).
- If `target` is not found, `bound` stays `-1`.
- `mid = left + (right - left) // 2` avoids overflow.
- **Time:** **O(log n)**. Two binary searches, and each one halves the range every step.
- **Space:** **O(1)**. Only `left`, `right`, `mid` and `bound`.

### Example: Time Based Key-Value Store

```python
from collections import defaultdict


class TimeMap:

    def __init__(self):
        self.store = defaultdict(list)
        

    def set(self, key: str, value: str, timestamp: int) -> None:
        self.store[key].append((timestamp,value))

    def get(self, key: str, timestamp: int) -> str:
        left = 0
        right = len(self.store[key]) - 1

        values = self.store[key]
        bound = ""

        while left <= right:
            mid = left + (right - left) // 2
            if values[mid][0] == timestamp:
                return values[mid][1]
            elif values[mid][0] < timestamp:
                bound = values[mid][1]
                left = mid + 1
            else:
                right = mid - 1
        return bound
```

- Each key keeps a **list of `(timestamp, value)`**. The timestamps are added in increasing order, so the list is **already sorted** by timestamp.
- `set`: just append.
- `get`: binary search on the timestamps.
  - Exact match: return that value.
  - `values[mid][0] < timestamp`: this value is a **candidate** (the latest one not after `timestamp`), so save it in `bound` and search to the **right** for a later one.
  - Otherwise search to the left.
- If no timestamp is small enough, `bound` stays `""`.
- **Time:** `set` is **O(1)** (an append). `get` is **O(log m)**, where `m` is the number of entries for that key.
- **Space:** **O(n)** for all the stored entries.

## Rotated, modified and partition searches

### Example: Search in Rotated Sorted Array

```python
class Solution:
    def search(self, nums: list[int], target: int) -> int:
        
        left = 0
        right = len(nums) - 1

        while left <= right:
            mid = left + (right - left) // 2

            if nums[mid] == target:
                return mid
            
            if nums[mid] >= nums[left]:

                if nums[mid] > target >= nums[left]:
                    right = mid - 1
                else:
                    left = mid + 1

            elif nums[mid] <= nums[right]:

                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1
        return -1
```

- After rotating, **one of the two halves is always sorted**. Find which one, then check whether `target` is inside it.
- `nums[mid] >= nums[left]`: the **left half** is sorted.
  - If `nums[left] <= target < nums[mid]`, the target is in the left half, so `right = mid - 1`.
  - Otherwise go right: `left = mid + 1`.
- Otherwise the **right half** is sorted (`nums[mid] <= nums[right]`).
  - If `nums[mid] < target <= nums[right]`, the target is in the right half, so `left = mid + 1`.
  - Otherwise go left: `right = mid - 1`.
- **Time:** **O(log n)**. Each step throws away half of the range.
- **Space:** **O(1)**. Only `left`, `right` and `mid`.

### Example: Find Minimum in Rotated Sorted Array

```python
class Solution:
    def findMin(self, nums: list[int]) -> int:
        left = 0
        right = len(nums) - 1

        while left <= right:
            if nums[left] <= nums[right]:
                return nums[left]

            mid = left + (right - left) // 2

            if nums[left] <= nums[mid]:
                left = mid + 1
            else:
                right = mid

        return nums[left]
```

- If `nums[left] <= nums[right]`, the part we are looking at is **already sorted**, so the smallest is at `left`. Return it.
- Otherwise find `mid`:
  - `nums[left] <= nums[mid]`: the **left half is sorted**, so the minimum must be in the **right half**: `left = mid + 1`.
  - Else the minimum is in the **left half, including `mid`**: `right = mid` (not `mid - 1`, because `mid` could be the minimum).
- **Time:** **O(log n)**. Each step throws away half of the range.
- **Space:** **O(1)**. Only `left`, `right` and `mid`.

### Example: Find Peak Element

```python
class Solution:
    def findPeakElement(self, nums: list[int]) -> int:
        left = 0
        right = len(nums) - 1

        while left <= right:

            mid = left + (right - left) // 2

            if mid > 0 and nums[mid] < nums[mid - 1]:
                right = mid - 1
            elif mid < len(nums) - 1 and nums[mid] < nums[mid + 1]:
                left = mid + 1
            else:
                return mid

        return -1
```

- A **peak** is bigger than both its neighbours. The array does not need to be sorted, but binary search still works, because we always **walk uphill**.
- If the left neighbour is **bigger** (`nums[mid] < nums[mid - 1]`), there is a peak on the left: `right = mid - 1`.
- Else if the right neighbour is **bigger** (`nums[mid] < nums[mid + 1]`), there is a peak on the right: `left = mid + 1`.
- Otherwise `mid` is bigger than both neighbours, so it is a peak: return `mid`.
- The checks `mid > 0` and `mid < len(nums) - 1` stop us from reading outside the array at the two ends.
- **Time:** **O(log n)**. Each step throws away half of the range.
- **Space:** **O(1)**. Only `left`, `right` and `mid`.

## Binary search on the answer

### Example: Koko Eating Bananas

```python
from math import ceil


class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:

        def min_integer(k):

            hours = 0

            for num in piles:
                hours = hours + ceil(num/k)

            return hours <= h

        l = 1
        r = max(piles)

        ans = r

        while l <= r:
            k = l + (r-l) // 2

            if min_integer(k):
                ans = k
                r = k - 1
            else:
                l = k + 1
        return ans
```

- Here we do not search in an array. We search in the **range of possible answers**: the eating speed `k`, from `1` to `max(piles)`.
- `min_integer(k)` is the **check**: with speed `k`, can Koko finish within `h` hours? (`hours <= h`)
- If `k` **works**, save it (`ans = k`) and try a **smaller** speed: `r = k - 1`.
- If `k` **does not work**, we need a **faster** speed: `l = k + 1`.
- This works because the check is monotonic: if a speed works, every faster speed works too.
- **Time:** **O(n · log(max(piles)))**. The binary search over the speeds takes log(max) steps, and each check goes through all `n` piles.
- **Space:** **O(1)**. Only a few variables.

## Complexity (important)

- **Time:** **O(log n)**. Each step halves the search range, so it takes about log₂ n steps.
- **Space:** **O(1)**. The iterative version only keeps `left`, `right` and `mid`.
- **Recursive version:** the space is **O(log n)** for the call stack.

### When the numbers change

- **2D matrix treated as one sorted list:** O(log(m · n)) time.
- **Binary search on the answer** (for example Koko Eating Bananas): O(n · log(range)). The binary search is over the range of possible answers, and each step runs an O(n) check.
- **Array that is not sorted yet:** sorting first costs O(n log n).
