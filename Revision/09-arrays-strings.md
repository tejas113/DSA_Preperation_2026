# Arrays and Strings — Revision Notes

## Arrays and Hashing

- `Counter`: the time complexity is **O(n)** and the space complexity is also **O(n)**.

### Example: Valid Anagram

```python
from collections import Counter


class Solution:
    def isAnagram(self, s: str, t: str) -> bool:

        return Counter(s) == Counter(t)
```

- `Counter` counts how many times each character appears.
- Two strings are anagrams if they have **exactly the same counts**, so we compare the two counters.
- **Time:** **O(n)**. Counting each string is one pass.
- **Space:** **O(n)**. In the worst case, every character is different, so the counter holds `n` entries. (If the strings only have lowercase letters, there are at most 26 entries, so it is O(1).)

### Example: Group Anagrams

```python
from collections import defaultdict


class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:

        ans = defaultdict(list)

        for i in range(len(strs)):
            s = "".join(sorted(strs[i]))

            ans[s].append(strs[i])

        return list(ans.values())
```

- Anagrams become the **same string when their letters are sorted**, so the sorted word is the **key** of the dictionary.
- For each word, sort it, and add the original word to the list stored under that key.
- At the end, each list in the dictionary is one group of anagrams.
- **Time:** **O(n · k log k)**, where `n` is the number of words and `k` is the length of the longest word (sorting each word costs `k log k`).
- **Space:** **O(n · k)** for the dictionary, which stores all the words.

### Example: Top K Frequent Elements (bucket sort)

```python
from collections import defaultdict


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:

        freq = [[] for i in range(len(nums)+1)]
        count = defaultdict(int)

        for n in nums:
            count[n] += 1

        for n,c in count.items():
            freq[c].append(n)

        res = []

        for i in range(len(freq)-1,0,-1):
            for n in freq[i]:
                res.append(n)
                if len(res) == k:
                    return res
```

- **Bucket sort:** make a list of buckets where the **index is the frequency**. `freq[c]` holds all the numbers that appear `c` times.
- A number can appear at most `len(nums)` times, so there are `len(nums) + 1` buckets.
- First count each number. Then put each number in the bucket of its count.
- Go through the buckets from the **highest frequency down**, and collect numbers until we have `k`.
- This avoids sorting or a heap, so it is faster than O(n log n).
- **Time:** **O(n)**. Counting, filling the buckets and reading them back are each one pass.
- **Space:** **O(n)** for the counter and the buckets.

### Example: Insert Delete GetRandom O(1)

```python
import random


class RandomizedSet:

    def __init__(self):
        self.numMap = {}
        self.nums = []  

    def insert(self, val: int) -> bool:
        if val in self.numMap:
            return False
        
        self.numMap[val] = len(self.nums)
        self.nums.append(val)
        return True
        
    def remove(self, val: int) -> bool:
        if val not in self.numMap:
            return False

        last_val = self.nums[-1]
        idx = self.numMap[val]
        self.nums[idx] = last_val
        self.numMap[last_val] = idx
        self.nums.pop()
        del self.numMap[val]
        return True

    def getRandom(self) -> int:
        return random.choice(self.nums)
```

- Use **two things together**: a **list** `nums` (so we can pick a random element) and a **dictionary** `numMap` that maps each value to its **index in the list** (so we can find it fast).
- `insert`: if the value is already there, return `False`. Otherwise save its index, append it to the list, and return `True`.
- `remove`: removing from the middle of a list is slow, so **swap the value with the last element**:
  - Move the last value into the removed value's spot, and update its index in the map.
  - Then `pop()` the last element of the list and delete the value from the map.
- `getRandom`: `random.choice` on the list.
- **Time:** **O(1)** for `insert`, `remove` and `getRandom`.
- **Space:** **O(n)** for the list and the dictionary.

### Example: Happy Number

```python
class Solution:
    def isHappy(self, n: int) -> bool:

        seen = set()

        while n != 1 and n not in seen:
            seen.add(n)
            n = sum(int(digit)**2 for digit in str(n))

        return n == 1
```

- Replace `n` with the **sum of the squares of its digits**, and repeat.
- It ends in one of two ways: it reaches `1` (happy), or it **loops forever** in a cycle (not happy).
- The set `seen` remembers the numbers we have already visited. If `n` is already in `seen`, we are in a **cycle**, so stop.
- `return n == 1`: happy only if we stopped because we reached `1`.
- **Time:** **O(log n)**. The number of digits is about log n, and the values quickly become small, so only a few steps are needed.
- **Space:** **O(log n)** for the set of visited numbers.

## Two Pointers

### Example: 3Sum

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:

        nums.sort()
        res = []

        for i,a in enumerate(nums):

            if i > 0 and nums[i] == nums[i-1]:
                continue

            l = i+1
            r = len(nums) - 1

            while l < r:

                if a + nums[l] + nums[r] < 0:
                    l += 1
                elif a + nums[l] + nums[r] > 0:
                    r -= 1
                else:
                    res.append([a,nums[l],nums[r]])
                    l += 1
                    r -= 1

                    while l < r and nums[l-1] == nums[l]:
                        l += 1
        return res
```

- **Sort first.** Then fix one number `a` (the loop over `i`), and use **two pointers** `l` and `r` on the rest to find the other two.
- Sum too **small** (`< 0`): move `l` right to get a bigger sum. Sum too **big** (`> 0`): move `r` left to get a smaller sum.
- Sum is `0`: save the triplet, then move both pointers.
- **Skip duplicates** so the same triplet is not saved twice:
  - for `a`: `if i > 0 and nums[i] == nums[i-1]: continue`.
  - for `l`: after a match, keep moving `l` while it is equal to the previous value.
- **Time:** **O(n²)**. Sorting is O(n log n), and for each `a` the two pointers go through the rest once.
- **Space:** **O(1)** extra, not counting the output (the sort may use some extra space, depending on the language).

### Example: Sort Colors

```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        l, r = 0, len(nums) - 1
        i = 0

        while i <= r:
            if nums[i] == 0:
                nums[l], nums[i] = nums[i], nums[l]
                l += 1
                i += 1
            elif nums[i] == 2:
                nums[r], nums[i] = nums[i], nums[r]
                r -= 1
            else:
                i += 1
```

- Three pointers: `l` is where the next `0` goes, `r` is where the next `2` goes, and `i` is the element we are looking at.
- Everything **before `l`** is `0`. Everything **after `r`** is `2`. Everything between `l` and `i` is `1`.
- `nums[i] == 0`: swap it to the left side (`l`), then move **both** `l` and `i`.
- `nums[i] == 2`: swap it to the right side (`r`), then move `r` only. **Do not move `i`**, because the element we just swapped in from the right has not been checked yet.
- `nums[i] == 1`: it is already in the right place, so just move `i`.
- It changes `nums` in place and returns nothing.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

## Sliding Window

### Example: Best Time to Buy and Sell Stock

```python
def maxProfit(prices: list[int]) -> int:
    min_price = float("inf")
    max_profit = 0
    for price in prices:
        if price < min_price:
            min_price = price
        elif price - min_price > max_profit:
            max_profit = price - min_price
    return max_profit
```

- Go through the prices once and keep two things:
  - `min_price`: the **lowest price so far** (the best day to buy).
  - `max_profit`: the **best profit so far**.
- A **lower** price becomes the new `min_price` (a better day to buy).
- Otherwise, check the profit if we **sell today**: `price - min_price`. If it is bigger than `max_profit`, update it.
- We can only sell **after** we buy, which is why `min_price` only looks at the days already passed.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Longest Repeating Character Replacement

**Original question (LC 424):** Given a string `s` of uppercase letters and an integer `k`, you may change at most `k` characters. Return the length of the longest substring containing the same letter after the changes.

**Scenario:** A billboard shows a row of coloured bulbs. An electrician can swap at most `k` bulbs. What is the longest unbroken block of one colour they can create?

```python
from collections import defaultdict


class Solution:
    def characterReplacement(self, s: str, k: int) -> int:

        count = defaultdict(int)
        l = 0 

        n = len(s)

        max_res = float('-inf')
        max_freq = 0

        for r in range(n):

            count[s[r]] += 1
            max_freq = max(max_freq,count[s[r]])

            while (r-l+1) - max_freq > k:
                count[s[l]] -= 1
                l += 1
                max_freq = max(count.values())

            max_res = max(max_res,(r-l+1))

        return max_res
```

- The window is `s[l..r]`, and `count` holds how many times each letter appears in it.
- `max_freq` is the count of the **most common letter** in the window. We keep that letter and **change all the others**.
- Letters to change = `(r - l + 1) - max_freq` (window size minus the most common letter).
- If that is **more than `k`**, the window is not allowed. **Shrink** it from the left (`l += 1`) and update the counts.
- After the window is valid, save its size in `max_res`.
- In the scenario: the window is a stretch of bulbs, `max_freq` is the most common colour in it, and the other bulbs are the ones the electrician must swap.
- **Time:** **O(n)**. Each of `l` and `r` only moves forward. The `max(count.values())` looks at at most 26 letters, so it is O(1).
- **Space:** **O(1)**. At most 26 uppercase letters in `count`.

### Example: Minimum Size Subarray Sum

**Original question (LC 209):** Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a contiguous subarray whose sum is at least `target`, or `0` if none exists.

**Scenario:** A courier's log lists parcels delivered each day (never negative). What is the shortest run of consecutive days that adds up to at least `T` parcels?

```python
class Solution:
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:
        l = 0
        current_sum = 0
        min_len = float("inf")

        for r in range(len(nums)):
            current_sum += nums[r]

            while current_sum >= target:
                min_len = min(min_len, r - l + 1)
                current_sum -= nums[l]
                l += 1
        return min_len if min_len != float("inf") else 0
```

- The window is `nums[l..r]`, and `current_sum` is its sum. `r` **grows** the window by adding the next number.
- While the sum is **big enough** (`current_sum >= target`): save the window size, then **shrink** from the left (subtract `nums[l]`, `l += 1`) to try to find a **shorter** one.
- This only works because the numbers are **positive**: adding makes the sum bigger and removing makes it smaller.
- If no window ever reached the target, `min_len` is still infinity, so return `0`.
- In the scenario: the window is a run of days, `current_sum` is the parcels in it, and we keep shrinking the run as long as it still reaches `T`.
- **Time:** **O(n)**. Each of `l` and `r` only moves forward, so each index is visited at most twice.
- **Space:** **O(1)**.

### Example: Minimum Window Substring

**Original question (LC 76):** Given strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. Return `""` if none exists.

**Scenario:** A support agent must find the shortest excerpt of a long chat transcript that mentions every keyword letter from a checklist, as many times as the checklist requires.

```python
from collections import Counter, defaultdict


class Solution:
    def minWindow(self, s: str, t: str) -> str:

        t_freq = Counter(t)
        have = 0
        have,need = 0,len(t_freq)
        s_freq = defaultdict(int)
        res = [-1,-1]
        res_len = float('inf')

        l = 0

        for r in range(len(s)):

            char = s[r]
            s_freq[char] += 1

            if char in t_freq and s_freq[char] == t_freq[char]:
                have += 1

            while have == need:
                if (r-l+1) < res_len:
                    res_len = r-l+1
                    res = [l,r]

                left_char = s[l]
                s_freq[left_char] -= 1
                
                if left_char in t_freq and s_freq[left_char] < t_freq[left_char]:
                    have -= 1
                
                l += 1

        l,r = res
        return s[l : r + 1] if res_len != float("inf") else ""
```

- `t_freq` is what we **need** (how many of each letter), and `s_freq` is what the **window has**.
- `need` is the number of **different letters** in `t`. `have` is how many of those letters the window already has **enough** of.
- Grow the window with `r`. When a letter reaches **exactly** the amount we need, `have += 1`.
- While `have == need`, the window is **valid**: save it if it is the shortest so far, then **shrink** from the left. If removing a letter drops it **below** what we need, `have -= 1`, and the window is no longer valid.
- At the end, return the saved window, or `""` if there never was one.
- In the scenario: the window is an excerpt of the transcript, `t_freq` is the checklist, and we shrink the excerpt as long as it still covers the whole checklist.
- **Time:** **O(m + n)**, where `m = len(s)` and `n = len(t)`. `l` and `r` each go through `s` once.
- **Space:** **O(k)**, where `k` is the number of different characters in `s` and `t` (the two frequency maps).

### Example: Sliding Window Maximum

**Original question (LC 239):** Given an integer array `nums` and a window size `k` that moves one step at a time from the left to the right, return the maximum of each window.

**Scenario:** A monitoring dashboard receives per-minute CPU readings. It must show the highest reading within every 5-minute stretch as time moves on.

```python
from collections import deque


class Solution:
    def maxSlidingWindow(self, nums: list[int], k: int) -> list[int]:

        q = deque()
        output = []
        l,r = 0,0

        for r in range(len(nums)):
            while q and q[-1] < nums[r]:
                q.pop()
            q.append(nums[r])

            if (r + 1) >= k:
                output.append(q[0])

                if nums[l] == q[0]:
                    q.popleft()
                l += 1

        return output
```

- The deque `q` keeps the numbers of the window in **decreasing order**, so the **front `q[0]` is always the maximum**.
- Adding `nums[r]`: remove every number from the **back** that is **smaller** than it. They can never be the maximum while the new one is in the window.
- Once the window has `k` numbers (`r + 1 >= k`), save the maximum `q[0]`.
- Then move the window: if the number leaving (`nums[l]`) is the front of the deque, remove it from the front. Then `l += 1`.
- In the scenario: the window is the last 5 minutes of readings, and the front of the deque is always the highest reading in that stretch.
- **Time:** **O(n)**. Each number is added to the deque once and removed at most once.
- **Space:** **O(k)** for the deque (the output is O(n - k + 1)).

### Example: Longest Substring with At Most K Distinct Characters

**Original question (LC 340):** Given a string `s` and an integer `k`, return the length of the longest substring of `s` that contains at most `k` distinct characters.

```python
from collections import defaultdict


class Solution:
    def lengthOfLongestSubstringKDistinct(self, s: str, k: int) -> int:
        if k == 0 or not s:
            return 0

        char_count = defaultdict(int)
        l = 0
        max_len = 0

        for r in range(len(s)):
            char_count[s[r]] += 1

            # Shrink window if distinct character count exceeds k
            while len(char_count) > k:
                char_count[s[l]] -= 1
                if char_count[s[l]] == 0:
                    del char_count[s[l]]
                l += 1

            max_len = max(max_len, r - l + 1)

        return max_len
```

- The window is `s[l..r]`, and `char_count` holds how many times each character appears in it.
- `len(char_count)` is the number of **different characters** in the window.
- If it is **more than `k`**, shrink from the left: lower the count of `s[l]`, and **delete it from the dictionary when it reaches 0** (otherwise it would still count as a distinct character).
- After the window is valid, save its size in `max_len`.
- `k == 0` or an empty string returns `0` at the start.
- **Time:** **O(n)**. `l` and `r` only move forward.
- **Space:** **O(k)**. The dictionary holds at most `k + 1` characters.

### Example: Substring with Concatenation of All Words

**Original question (LC 30):** Given a string `s` and an array of strings `words`, all of the same length, return the starting indices of all the substrings of `s` that are a concatenation of every word in `words` exactly once, in any order, with no characters in between.

```python
from collections import Counter

class Solution:
    def findSubstring(self, s: str, words: list[str]) -> list[int]:
        if not s or not words:
            return []

        word_len = len(words[0])
        num_words = len(words)
        target_count = Counter(words)
        res = []

        # Run a word-level sliding window starting at each possible offset (0 to word_len - 1)
        for offset in range(word_len):
            left = offset
            seen = Counter()
            matched_words = 0

            # Jump one word_len at a time
            for right in range(offset, len(s) - word_len + 1, word_len):
                word = s[right : right + word_len]

                if word in target_count:
                    seen[word] += 1
                    matched_words += 1

                    # If we have too many copies of 'word', shrink window from the left
                    while seen[word] > target_count[word]:
                        left_word = s[left : left + word_len]
                        seen[left_word] -= 1
                        matched_words -= 1
                        left += word_len

                    # If total matched words equals len(words), record the starting index
                    if matched_words == num_words:
                        res.append(left)
                else:
                    # Invalid word breaks the chain: reset the window right after this word
                    seen.clear()
                    matched_words = 0
                    left = right + word_len

        return res
```

- All the words have the **same length** (`word_len`), so the window moves **one word at a time**, not one character.
- A word-by-word window can start at **`word_len` different positions** (the offsets `0` to `word_len - 1`), so we run the window once for each offset.
- `target_count` is how many copies of each word we need, and `seen` is how many the window has.
- A word that is **in** the list is counted. If the window has **too many copies** of it, shrink from the left (one word at a time) until it is fine.
- When `matched_words == num_words`, the window is a valid concatenation, so save `left`.
- A word that is **not in** the list breaks the chain, so clear everything and restart the window **after** that word.
- **Time:** **O(n · word_len)**, where `n = len(s)`. For each offset, the window goes through about `n / word_len` words, and cutting out each word costs `word_len`.
- **Space:** **O(m · word_len)**, where `m` is the number of words, for `target_count` and `seen`.

## Prefix Sum and Kadane

### Example: Maximum Subarray (Kadane's algorithm)

**Original question (LC 53):** Given an integer array `nums`, find the contiguous non-empty subarray with the largest sum, and return its sum.

**Scenario:** A fund reports its daily profit or loss in a long list. Over which run of consecutive days did it earn the most in total, and how much was that?

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:

        n = len(nums)

        current_sum = 0
        max_sum = float('-inf')

        for num in nums:
            if current_sum < 0:
                current_sum = 0
            current_sum += num

            max_sum = max(max_sum,current_sum)

        return max_sum
```

- `current_sum` is the best sum of a subarray that **ends at the current number**.
- If `current_sum` is **negative**, it can only make the next sum smaller, so **throw it away** (`current_sum = 0`) and start a new subarray at this number.
- Add the number, then update `max_sum` with the best sum seen so far.
- `max_sum` starts at minus infinity so that an array of all negative numbers still returns its biggest (least negative) number.
- In the scenario: `current_sum` is the profit of the current run of days. When the run is losing money overall, drop it and start fresh from today.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Subarray Sum Equals K (prefix sum)

**Original question (LC 560):** Given an integer array `nums` and an integer `k`, return the total number of contiguous subarrays whose sum equals `k`.

**Scenario:** An account statement lists the daily net change (credits and debits). How many different stretches of consecutive days net out to exactly `K`?

```python
from collections import defaultdict
from typing import List


class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:

        sub_num = defaultdict(int)
        sub_num[0] = 1
        current_sum = 0
        count = 0

        n = len(nums)

        for num in nums:

            current_sum += num

            if current_sum - k in sub_num:
                count += sub_num[current_sum - k]
            
            sub_num[current_sum] += 1

        return count
```

- `current_sum` is the **prefix sum**: the sum of all the numbers from the start up to now.
- A subarray ending now has sum `k` if an **earlier prefix sum** equals `current_sum - k`. (The difference between the two prefix sums is exactly that subarray.)
- `sub_num` counts **how many times each prefix sum has appeared**. Every earlier prefix with the value `current_sum - k` gives one subarray, so add `sub_num[current_sum - k]` to `count`.
- `sub_num[0] = 1` at the start covers subarrays that **begin at the first number** (the empty prefix has sum `0`).
- Add the current prefix sum to `sub_num` **after** checking.
- This works with **negative numbers** too, which a sliding window cannot do.
- In the scenario: the running balance up to each day. A stretch nets out to `K` when the balance today minus the balance at an earlier day is `K`.
- **Time:** **O(n)**. One pass. **Space:** **O(n)** for the dictionary of prefix sums.

## Intervals

### Example: Merge Intervals

**Original question (LC 56):** Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the input.

**Scenario:** A calendar app holds a pile of booked time blocks in no particular order. Show the user the continuous busy periods, with overlapping blocks combined.

```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:

        intervals.sort()
        results = []

        results.append(intervals[0])

        for start,end in intervals[1:]:
            if start <= results[-1][1]:
                results[-1][1] = max(end,results[-1][1])
            else:
                results.append([start,end])

        return results
```

- **Sort** the intervals by their start time first, so overlapping ones are next to each other.
- Start `results` with the first interval.
- For each next interval, compare its `start` with the **end of the last interval in `results`**:
  - `start <= results[-1][1]`: they **overlap**, so **merge** by extending the end to the bigger of the two ends: `max(end, results[-1][1])`.
  - Otherwise there is a gap, so add it as a **new interval**.
- Use `max` when merging, because the new interval can be **inside** the last one (its end is smaller).
- In the scenario: after sorting the booked blocks by start time, a block that starts before the current busy period ends is part of that busy period.
- **Time:** **O(n log n)**, because of the sort. The loop after it is O(n).
- **Space:** **O(n)** for `results` (plus the sort's own working space).

### Example: Non-overlapping Intervals

**Original question (LC 435):** Given an array of `intervals`, return the minimum number of intervals you need to remove to make the rest non-overlapping.

**Scenario:** An events team has a list of activities with start and end times. What is the fewest number of activities to cancel so that the rest never clash?

```python
class Solution:
    def eraseOverlapIntervals(self, intervals: list[list[int]]) -> int:

        intervals.sort(key = lambda x : x[1])

        results = []
        results.append(intervals[0])
        removals = 0

        for start,end in intervals[1:]:
            if start < results[-1][1]:
                removals += 1
            else:
                results.append([start,end])

        return removals
```

- This time **sort by the END time**, not the start. The interval that **ends earliest** leaves the most room for the others, so we always **keep** it.
- Keep the first interval. For each next one, compare its `start` with the **end of the last kept interval**:
  - `start < results[-1][1]`: they **overlap**, so **remove** the new one (`removals += 1`). It ends later than the one we kept, so it is the worse choice.
  - Otherwise there is no overlap, so **keep** it.
- An interval that only **touches** (`start == end` of the last one) is **not** an overlap, which is why the check is `<` and not `<=`. (In Merge Intervals it was `<=`, because there touching intervals are merged.)
- The answer is the number of removals.
- In the scenario: always keep the activity that **finishes first**, and cancel any activity that starts before it ends.
- **Time:** **O(n log n)**, because of the sort. **Space:** **O(n)** for `results` (plus the sort's own working space).

### Example: Meeting Rooms II

**Original question (LC 253, premium):** Given an array of meeting time intervals where `intervals[i] = [start_i, end_i]`, return the minimum number of conference rooms required.

**Scenario:** A conference centre has a day's list of sessions with start and end times. How many rooms must it open so that no two simultaneous sessions share a room?

```python
class Solution:
    def minMeetingRooms(self, intervals: list[list[int]]) -> int:
        start = sorted([i[0] for i in intervals])
        end = sorted([i[1] for i in intervals])

        res, count = 0, 0
        s, e = 0, 0

        while s < len(intervals):
            if start[s] < end[e]:
                s += 1
                count += 1
            else:
                e += 1
                count -= 1

            res = max(res, count)

        return res
```

- Sort the **start times** and the **end times** separately. We do not need to know which start belongs to which end. We only care how many meetings are **running at the same time**.
- Walk through time with two pointers, `s` for starts and `e` for ends. At each step, look at whichever event comes **first**:
  - `start[s] < end[e]`: a meeting **starts** before the earliest running meeting ends, so we **need a room**: `count += 1`.
  - Otherwise a meeting **ends** (at or before the next start), so a room is **freed**: `count -= 1`.
- `count` is the number of rooms in use right now. The answer is the **biggest `count`** we ever see (`res`).
- A meeting that ends exactly when another starts does **not** need an extra room, which is why the check is `<` and not `<=`.
- In the scenario: `count` is how many sessions are running at that moment, and the rooms to open equals the busiest moment of the day.
- **Time:** **O(n log n)**, because of the two sorts. **Space:** **O(n)** for the two sorted lists.

### Example: Interval List Intersections

**Original question (LC 986):** You are given two lists of closed intervals, `firstList` and `secondList`, each pairwise disjoint and sorted. Return the intersection of the two lists.

**Scenario:** Two colleagues each have a list of free time slots for the day, in time order and without overlaps inside each list. When are they both free?

```python
class Solution:
    def intervalIntersection(self, firstList: list[list[int]], secondList: list[list[int]]) -> list[list[int]]:

        i = 0
        j = 0

        res = []

        while i < len(firstList) and j < len(secondList):
            start = max(firstList[i][0],secondList[j][0])
            end = min(firstList[i][1],secondList[j][1])

            if start <= end:
                res.append([start,end])

            if firstList[i][1] < secondList[j][1]:
                i += 1
            else:
                j += 1
        return res
```

- Use **two pointers**, `i` on the first list and `j` on the second list. Both lists are already **sorted**.
- The overlap of two intervals starts at the **later start** (`max` of the starts) and ends at the **earlier end** (`min` of the ends).
- If `start <= end`, there is a real overlap, so save `[start, end]`. Otherwise the two intervals do not touch.
- Then move the pointer of the interval that **ends first** (the smaller end). It cannot overlap with anything else in the other list.
- In the scenario: the common free time of two colleagues is the later start of their two slots up to the earlier end, if that is a valid stretch.
- **Time:** **O(m + n)**, where `m` and `n` are the sizes of the two lists. Each pointer only moves forward.
- **Space:** **O(1)** extra, not counting the output list.

### Example: Minimum Number of Arrows to Burst Balloons

**Original question (LC 452):** Balloons are given as horizontal spans `points[i] = [x_start, x_end]`. An arrow shot vertically at `x` bursts every balloon with `x_start <= x <= x_end`. Return the minimum number of arrows needed to burst all balloons.

**Scenario:** A carnival wall has paint strips of different widths, and one dart thrown straight at position `x` pops every strip it crosses. What is the fewest number of darts to pop them all?

```python
class Solution:
    def findMinArrowShots(self, points: list[list[int]]) -> int:

        points.sort(key = lambda x : x[1])

        results = []
        results.append(points[0])

        arrows = 1

        for start,end in points[1:]:
            if start > results[-1][1]:
                arrows += 1
                results.append([start,end])

        return arrows
```

- **Sort by the END position**, as in Non-overlapping Intervals. Shoot the first arrow at the **end** of the first balloon. That is the furthest right it can go and still burst it, so it also bursts the most other balloons.
- For each next balloon, compare its `start` with the **end of the last balloon where we shot**:
  - `start > results[-1][1]`: the arrow does **not reach** it, so we need a **new arrow** (`arrows += 1`), shot at the end of this balloon.
  - Otherwise the current arrow already bursts it, so do nothing.
- Touching counts as a hit (`x_start <= x <= x_end`), which is why the new arrow is needed only when `start > end`, not `>=`.
- In the scenario: a dart thrown at the right edge of the first strip pops every strip that starts at or before that spot.
- **Time:** **O(n log n)**, because of the sort. **Space:** **O(n)** for `results` (plus the sort's own working space).

## In-place Array Manipulations

### Example: Remove Element (reader / writer pointers)

**Original question (LC 27):** Given an integer array `nums` and a value `val`, remove all occurrences of `val` in place. The relative order of the other elements may be changed (the write-up keeps it). Return `k`, the number of elements not equal to `val`; the first `k` slots must hold them.

**Scenario:** A list of user records has to drop every entry with a given banned ID, reusing the same array. Report how many entries remain.

```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        n = len(nums)
        idx = 0

        for i in range(n):
            if nums[i] == val:
                continue
            else:
                nums[idx] = nums[i]
                idx += 1
        return idx
```

- **Reader / writer pointers:** `i` is the **reader**, and it looks at every element. `idx` is the **writer**, and it marks the next slot to fill.
- If `nums[i] == val`, skip it (the reader moves on, the writer stays).
- Otherwise copy `nums[i]` to the writer's slot, `nums[idx] = nums[i]`, and move the writer: `idx += 1`.
- The writer never goes past the reader, so nothing we still need is overwritten.
- When the loop ends, `idx` is the number of kept elements, and the first `idx` slots hold them.
- In the scenario: the reader looks at every user record, and the writer packs the records that are not banned to the front of the same array.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**. No extra array.

### Example: Remove Duplicates from Sorted Array

**Original question (LC 26):** Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in place so each unique element appears only once, keeping the relative order. Return the number of unique elements `k`.

**Scenario:** A log of IDs is already in order, with repeated entries. Compact the same array so each ID appears once, and report how many IDs remain.

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        writer_pointer = 1

        for i in range(1,len(nums)):
            if nums[i] == nums[writer_pointer - 1]:
                continue
            else:
                nums[writer_pointer] = nums[i]
                writer_pointer += 1
        return writer_pointer
```

- Same reader / writer idea. The first element is always kept, so the writer (`writer_pointer`) starts at `1` and the reader `i` starts at `1`.
- Compare the reader with the **last element we kept**, `nums[writer_pointer - 1]`. Because the array is **sorted**, all the duplicates are next to each other.
  - Same value: it is a duplicate, so skip it.
  - Different value: it is new, so copy it to the writer's slot and move the writer.
- When the loop ends, `writer_pointer` is the number of unique elements, and the first `writer_pointer` slots hold them in order.
- In the scenario: the reader walks the sorted log of IDs, and the writer keeps only the first copy of each ID at the front of the same array.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Remove Duplicates from Sorted Array II

**Original question (LC 80):** Given a sorted integer array `nums`, remove some duplicates in place so that each unique element appears at most twice. Return the new length.

**Scenario:** An ordered event log may keep at most two entries per ID. Trim the log in place and report its new length.

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if len(nums) <= 1:
            return len(nums)

        writer = 2

        for reader in range(2, len(nums)):
            if nums[reader] != nums[writer - 2]:
                nums[writer] = nums[reader]
                writer += 1

        return writer
```

- Same reader / writer idea, but each value may stay **at most twice**. The first **two** elements are always fine, so both `writer` and `reader` start at `2`. An array with 0 or 1 element is returned as it is.
- Compare the reader with the element **two slots behind the writer** (`nums[writer - 2]`):
  - **Different** from it: the value has been kept fewer than two times, so copy it to the writer's slot and move the writer.
  - **Same** as it: the last two kept elements are already this value, so a third copy is a duplicate, so skip it.
- This works because the array is **sorted**, so equal values are next to each other.
- To allow at most `k` copies, use `writer = k` and compare with `nums[writer - k]`.
- In the scenario: the writer keeps the first two entries of each ID and skips any later entry of that same ID.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Jump Game

**Original question (LC 55):** You are given an integer array `nums`; you start at index `0`, and each `nums[i]` is the maximum jump length from `i`. Return `true` if you can reach the last index.

**Scenario:** A path of stepping stones has a number on each stone: the farthest you can leap from it. Starting on the first stone, can you get to the last one?

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:

        max_reach = 0
        n = len(nums)
        target = len(nums) - 1

        for i in range(n):
            if i > max_reach:
                return False
            
            max_reach = max(max_reach,i+nums[i])

        return True
```

- `max_reach` is the **farthest index** we can reach so far. We do not need to track the exact jumps.
- Go through the indexes from left to right. If the index `i` is **past `max_reach`**, we can never get to it, so return `False`.
- Otherwise, from `i` we can reach as far as `i + nums[i]`, so update `max_reach` with the bigger value.
- If the loop finishes, every index was reachable, including the last one, so return `True`.
- In the scenario: `max_reach` is the farthest stone we can get to from the stones we have already reached. If the next stone is beyond it, we are stuck.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Jump Game II

**Original question (LC 45):** Given the same setup as Jump Game, return the minimum number of jumps to reach the last index. It is guaranteed you can reach it.

**Scenario:** On the same stepping stones, what is the fewest number of leaps needed to get from the first stone to the last?

```python
class Solution:
    def jump(self, nums: list[int]) -> int:

        n = len(nums)
        current_end = 0
        max_reach = 0
        jumps = 0

        for i in range(n-1):
            
            max_reach = max(max_reach,i+nums[i])

            if i == current_end:
                jumps += 1
                current_end = max_reach

        return jumps
```

- Think of the jumps as **levels** (like BFS). `current_end` is the **farthest index** the current jump can reach, and `max_reach` is the farthest index we can reach with **one more** jump.
- Go through the indexes, and at each one update `max_reach` with `i + nums[i]`.
- When we arrive at `current_end`, we have used up everything the current jump can reach, so we **must jump again**: `jumps += 1`, and the new `current_end` is `max_reach`.
- The loop stops at `n - 1`, because we do not need to jump **from** the last index.
- In the scenario: from the stones we can reach with the current leap, always choose the one that lets us leap the farthest next.
- **Time:** **O(n)**. One pass. **Space:** **O(1)**.

### Example: Gas Station

**Original question (LC 134):** There are `n` gas stations on a circular route. `gas[i]` is the fuel at station `i`, and `cost[i]` is the fuel to travel from `i` to `i + 1`. Return the starting station's index if you can complete the circuit once clockwise starting with an empty tank, otherwise `-1`. A solution, if it exists, is unique.

**Scenario:** A delivery truck runs a loop of depots. Each depot gives some fuel, and the leg to the next depot burns some fuel. Which depot should it start from to finish the loop without running dry?

```python
class Solution:
    def canCompleteCircuit(self, gas: list[int], cost: list[int]) -> int:
        
        if sum(gas) < sum(cost):
            return -1

        total = 0
        res = 0

        for i in range(len(gas)):
            total += (gas[i] - cost[i])

            if total < 0:
                total = 0
                res = i + 1
        
        return res
```

- **Check 1:** if the total gas is **less than** the total cost, the loop is impossible from anywhere, so return `-1`.
- If the total gas is enough, **an answer is guaranteed to exist**. We only need to find the start.
- `total` is the fuel in the tank as we drive from the current start `res`. At each station: add the gas, subtract the cost.
- If `total` becomes **negative**, we ran dry, so **none of the stations from `res` up to `i` can be the start**. Reset the tank (`total = 0`) and try the **next station** as the start: `res = i + 1`.
- After the loop, `res` is the answer.
- In the scenario: if the truck runs dry on the way from a depot, no depot before that point could have been a good start, so the next depot becomes the new candidate.
- **Time:** **O(n)**. `sum(gas)` and `sum(cost)` are each one pass, and so is the loop. **Space:** **O(1)**.

## String Manipulation and Parsing

### Example: Integer to Roman

```python
class Solution:
    def intToRoman(self, num: int) -> str:

        value_map = [
            (1000, 'M'), (900, 'CM'), (500, 'D'), (400, 'CD'),
            (100, 'C'),  (90, 'XC'),  (50, 'L'),  (40, 'XL'),
            (10, 'X'),   (9, 'IX'),   (5, 'V'),   (4, 'IV'),
            (1, 'I')
        ]

        roman = []
        for val,symbol in value_map:
            if num == 0:
                break

            count = num // val
            roman.append(symbol * count)
            num %= val
        return "".join(roman)
```

- Make a list of **value and symbol pairs**, from the **biggest to the smallest**. It includes the special cases `900` (`CM`), `400` (`CD`), `90`, `40`, `9` and `4`, so we do not need extra rules.
- Go through the list. For each value, see **how many times it fits** into `num`: `count = num // val`. Add the symbol that many times.
- Then keep the rest: `num %= val`.
- Stop early when `num` is `0`.
- Join the pieces into one string at the end.
- Example: `1994` becomes `M` (1000) + `CM` (900) + `XC` (90) + `IV` (4) = `MCMXCIV`.
- **Time:** **O(1)**. The list always has 13 entries, and the answer length is limited, because the number is at most 3999. **Space:** **O(1)**.

### Example: Zigzag Conversion

**Original question (LC 6):** The string `s` is written in a zigzag pattern on `numRows` rows, then read line by line. Return the string read row by row.

**Scenario:** A banner printer lays text out in a zigzag over a fixed number of lines, and the output must be read line by line.

```python
class Solution:
    def convert(self, s: str, numRows: int) -> str:

        if numRows == 1 or numRows >= len(s):
            return s

        rows = [''] * numRows
        current_row = 0
        step = 1

        for char in s:
            rows[current_row] += char

            if current_row == numRows - 1:
                step = -1
            elif current_row == 0:
                step = 1
            
            current_row += step

        return "".join(rows)
```

- Do **not** build the zigzag. Just find **which row each character goes to**. The row number goes **down** `0, 1, 2, ...` to the last row, then **back up**, and so on.
- `rows` holds one string for each row. `current_row` is the row for the current character, and `step` is `+1` (going down) or `-1` (going up).
- Add the character to its row, then **flip the direction** at the top row (`step = 1`) and at the bottom row (`step = -1`), and move `current_row`.
- At the end, join the rows from top to bottom.
- **Edge case:** with one row, or at least as many rows as characters, the zigzag does not change the string, so return it as it is. (This also avoids a bug with `step` when `numRows == 1`.)
- In the scenario: the banner text is dropped one character at a time into its line, bouncing between the first and the last line.
- **Time:** **O(n)**. One pass over the characters. **Space:** **O(n)** for the rows.

