# Heaps — Revision Notes

## Complexity (important)

- The general time complexity for a heap is **O(n log k)**.
- The space complexity is **O(k)**.
- This is for the usual case where the heap holds at most **k** elements: each of the `n` elements is pushed (and maybe popped) once, and each push or pop costs **O(log k)**.

## General heap

### Example: Kth Largest Element in a Stream

```python
import heapq

class KthLargest:
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.min_heap = nums
        heapq.heapify(self.min_heap)
        while len(self.min_heap) > self.k:
            heapq.heappop(self.min_heap)

    def add(self, val: int) -> int:
        heapq.heappush(self.min_heap, val)
        if len(self.min_heap) > self.k:
            heapq.heappop(self.min_heap)
        return self.min_heap[0]
```

- To get the **k-th largest**, keep a **min-heap of size k**. It holds the `k` biggest numbers seen so far.
- The top of the min-heap (`min_heap[0]`) is the **smallest of those k**, which is the **k-th largest**.
- When the heap grows to `k + 1`, pop the smallest. It cannot be in the top `k`.
- Python's `heapq` is a min-heap. `heapify` turns the list into a heap, `heappush` adds, and `heappop` removes the smallest.
- **Time:** `__init__` is **O(n log n)** (`heapify` is O(n), then up to `n - k` pops of O(log n) each). Each `add` is **O(log k)**.
- **Space:** **O(k)**, the heap holds at most `k` numbers after the setup.

## Custom ordering in the heap

### Example: Top K Frequent Words

```python
import heapq
from collections import Counter

class Pair:
    def __init__(self,count,word):
        self.count = count
        self.word = word

    def __lt__(self,other):
        if self.count != other.count:
            return self.count < other.count

        return self.word > other.word

class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        
        freq_map = Counter(words)
        min_heap = []
        res = []

        for word,count in freq_map.items():
            heapq.heappush(min_heap,Pair(count,word))

            if len(min_heap) > k:
                heapq.heappop(min_heap)

        while min_heap:
            res.append(heapq.heappop(min_heap).word)

        return res[::-1]
```

- Count the words first with `Counter`, then keep a **min-heap of size k**, the same as in the general heap above.
- The `Pair` class has a custom `__lt__` that tells the heap how to compare two items:
  - **Smaller count** is smaller.
  - On a **tie** in count, the **bigger word** (alphabetically) is treated as smaller. So it is popped first, and the alphabetically smaller word stays.
- The heap pops from the weakest to the strongest, so the result is **reversed** at the end (`res[::-1]`) to put the most frequent word first.
- **Time:** **O(n log k)**. Counting is O(n). Then each of the `m` different words is pushed (and maybe popped) at O(log k), and the final pops are O(k log k).
- **Space:** **O(n)** for the `Counter` (the heap itself is only O(k)), plus O(k) for the result.

## Heap with indexes (two sorted lists)

### Example: Find K Pairs with Smallest Sums

```python
import heapq

class Solution:
    def kSmallestPairs(self, nums1: list[int], nums2: list[int], k: int) -> list[list[int]]:
        if not nums1 or not nums2:
            return []

        min_heap = []
        result = []

        for i in range(min(len(nums1),k)):
            heapq.heappush(min_heap,(nums1[i] + nums2[0],i,0))

        while min_heap and len(result) < k:
            pair_sum,i,j = heapq.heappop(min_heap)
            result.append([nums1[i],nums2[j]])

            if j + 1 < len(nums2):
                heapq.heappush(min_heap, (nums1[i] + nums2[j+1], i, j+1))

        return result
```

- The heap holds `(sum, i, j)`: the sum of the pair `nums1[i] + nums2[j]` and the two indexes.
- **Start:** push the pair of each of the first `k` numbers of `nums1` with `nums2[0]`.
- **Each step:** pop the smallest sum and save that pair. Then push the **next pair in the same row**: `(i, j + 1)`.
- We never build all the pairs, only the ones that could be next. Stop when we have `k` pairs.
- **Time:** **O(k log k)**. The heap never holds more than `k` items, and we do at most `k` pops and pushes.
- **Space:** **O(k)** for the heap, plus O(k) for the result.

## Max-heap with a cooldown queue

### Example: Task Scheduler

```python
from collections import Counter, deque
import heapq


class Solution:

    def leastInterval(self, tasks: list[str], n: int) -> int:
        count = Counter(tasks)
        max_heap = [-val for val in count.values()]
        heapq.heapify(max_heap)

        time = 0
        q = deque()

        while max_heap or q:
            time += 1

            if max_heap:
                cnt = 1 + heapq.heappop(max_heap)
                if cnt:
                    q.append([cnt, time + n])

            if q and q[0][1] == time:
                heapq.heappush(max_heap, q.popleft()[0])

        return time
```

- Count each task. Put the counts in a **max-heap** (the counts are **negated**, because Python's `heapq` is a min-heap). Always do the task with the **most remaining** copies first.
- Each time unit (`time += 1`): pop the biggest count and do that task once. `1 + negative_count` lowers the count by 1.
- If copies are left, the task needs to **cool down** for `n` units. Put it in the queue `q` as `[remaining_count, time + n]`, where the second value is when it can run again.
- When the front of the queue is ready (`q[0][1] == time`), move it back into the heap.
- If both the heap and the queue are empty, every task is done. `time` is the answer. If the heap is empty but the queue is not, that time unit is **idle**.
- **Time:** **O(T)**, where `T` is the returned time. There are only 26 different tasks, so every heap operation is O(1).
- **Space:** **O(1)**. The counter, the heap and the queue hold at most 26 different tasks.

## Max-heap with a held character

### Example: Reorganize String

```python
from collections import Counter
import heapq


class Solution:

    def reorganizeString(self, s: str) -> str:
        count = Counter(s)
        max_heap = [[-cnt, char] for char, cnt in count.items()]
        heapq.heapify(max_heap)

        prev = None
        res = []

        while max_heap or prev:
            if prev and not max_heap:
                return ""

            cnt, char = heapq.heappop(max_heap)
            res.append(char)
            cnt += 1

            if prev:
                heapq.heappush(max_heap, prev)
                prev = None

            if cnt != 0:
                prev = [cnt, char]

        return "".join(res)
```

- Count each character and put the counts, negated, in a **max-heap**. Always use the character with the **most copies left**.
- Each step: pop the biggest, add its character to the result, and lower its count by 1 (`cnt += 1`, since `cnt` is negative).
- **Hold** that character in `prev` for one turn, so the **same character is never placed twice in a row**. Only if copies are left (`cnt != 0`).
- On the next turn, push the held `prev` back into the heap.
- If we still hold a character (`prev`) but the heap is **empty**, there is nothing else to place next to it, so it is **impossible**: return `""`.
- **Time:** **O(n log c)**, where `c` is the number of different characters. Since `c` is at most 26, this is **O(n)**.
- **Space:** **O(c)**, which is **O(1)** for at most 26 characters, plus O(n) for the result string.

## Sort plus max-heap (what can I afford?)

### Example: IPO

```python
import heapq

class Solution:
    def findMaximizedCapital(self, k: int, w: int, profits: list[int], capital: list[int]) -> int:
        n = len(profits)
        stocks = sorted(zip(capital, profits))
        max_heap = []

        i = 0
        for _ in range(k):
            while i < n and stocks[i][0] <= w:
                heapq.heappush(max_heap, -stocks[i][1])
                i += 1

            if not max_heap:
                break

            w += -heapq.heappop(max_heap)

        return w
```

- `w` is the capital we have now. We can do up to `k` projects.
- **Sort** the projects by the capital they need.
- Each round: push the profits of **all the projects we can afford** (`capital <= w`) into a **max-heap** (negated). `i` only moves forward, so each project is pushed once.
- Pick the **biggest profit** from the heap and add it to `w`. That makes more projects affordable for the next round.
- If the heap is empty, nothing is affordable, so stop.
- **Time:** **O(n log n)**. Sorting is O(n log n). Each project is pushed at most once, and there are at most `k` pops, so the heap work is O((n + k) log n).
- **Space:** **O(n)** for the sorted list and the heap.

## Two heaps

### Example: Find Median from Data Stream

```python
import heapq


class MedianFinder:

    def __init__(self):
        self.small = []
        self.large = []

    def addNum(self, num: int) -> None:
        heapq.heappush(self.small, -num)

        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)

        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        elif len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)

    def findMedian(self) -> float:
        if len(self.small) > len(self.large):
            return float(-self.small[0])
        return (-self.small[0] + self.large[0]) / 2.0
```

- Use **two heaps**: `small` is a **max-heap** for the lower half, and `large` is a **min-heap** for the upper half.
- The tops of the two heaps are the **middle** of the data, so the median is always at the top.
- **Rule 1:** everything in `small` is `<=` everything in `large`.
- **Rule 2 (sizes):** `small` has the same size as `large`, or **one more**.
- `addNum`: push to `small`, fix rule 1 if broken, then fix rule 2 by moving one element between the heaps.
- `findMedian`: if `small` is bigger, the median is its top. Otherwise it is the average of the two tops.
- **Time:** `addNum` is **O(log n)** (a few heap operations). `findMedian` is **O(1)** (it only reads the tops).
- **Space:** **O(n)**, because both heaps together hold all the numbers.
