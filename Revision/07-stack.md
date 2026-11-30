# Stack — Revision Notes

## Complexity (important)

- The general time complexity for a stack is **O(n)**.
- The space complexity is **O(n)**.
- Each element is pushed once and popped at most once, so the time is O(n). In the worst case, the stack holds all `n` elements, so the space is O(n).

## Popping from a stack

- While popping from a stack, **first check that the stack is not empty**, with the condition `if stack:`. Then pop.

  ```python
  if stack:
      stack.pop()
  ```

- Popping from an empty stack gives an error (`IndexError`).

## Collisions

### Example: Asteroid Collision

```python
class Solution:
    def asteroidCollision(self, asteroids: list[int]) -> list[int]:

        stack = []

        for a in asteroids:

            while stack and a < 0 and stack[-1] > 0:
                diff = a + stack[-1]

                if diff < 0:
                    stack.pop()
                elif diff > 0:
                    break
                else:
                    stack.pop()
                    break
            else:
                stack.append(a)

        return stack
```

- The stack holds the asteroids that are still alive.
- A collision happens only when the new asteroid `a` moves **left** (`a < 0`) and the top of the stack moves **right** (`stack[-1] > 0`).
- `diff = a + stack[-1]` tells who wins:
  - `diff < 0`: the new one is bigger. Pop the top, and keep checking against the next one.
  - `diff > 0`: the top is bigger. The new one is destroyed, so `break`.
  - `diff == 0`: both are the same size. Pop the top and `break`, so both are destroyed.
- The `else` belongs to the `while`. It runs only when the loop ended **without a `break`**, which means the new asteroid survived, so we push it.
- **Time:** **O(n)**. Each asteroid is pushed once and popped at most once.
- **Space:** **O(n)** for the stack.

## Monotonic Stack

### Example: Daily Temperatures

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:

        res = [0] * len(temperatures)
        stack = []

        for i,temp in enumerate(temperatures):

            while stack and temp > stack[-1][1]:
                idx,t = stack.pop()
                res[idx] = i - idx

            stack.append((i,temp))
        
        return res
```

- The stack holds `(index, temperature)` of the days that are **still waiting** for a warmer day. The temperatures in it go **down** from bottom to top (that is why it is called monotonic).
- For each new day, while the new `temp` is **warmer** than the top of the stack: pop that day and set its answer to the **distance in days**, `i - idx`.
- Then push the new day.
- Days left in the stack at the end never found a warmer day, so they keep `0`.
- **Time:** **O(n)**. Each day is pushed once and popped at most once.
- **Space:** **O(n)** for the stack (the result list is also O(n)).

### Example: Car Fleet

```python
class Solution:
    def carFleet(self, target: int, position: list[int], speed: list[int]) -> int:
        
        cars = sorted(zip(position,speed))

        stack = []

        for pos,speed in reversed(cars):

            time = (target - pos)/speed

            if not stack or time > stack[-1]:
                stack.append(time)

        return len(stack)
```

- Sort the cars by position, then go through them from the **closest to the target** to the farthest (`reversed`).
- `time = (target - pos) / speed` is how long the car needs to reach the target if nothing blocks it.
- If the car needs **more time** than the fleet in front (`time > stack[-1]`), it cannot catch up, so it is a **new fleet**: push it.
- If it needs **equal or less** time, it catches up and joins the fleet in front, so do not push.
- The answer is the **size of the stack**, which is the number of fleets.
- **Time:** **O(n log n)**, because of the sort. The loop after it is O(n).
- **Space:** **O(n)** for the sorted list and the stack.

### Example: Largest Rectangle in Histogram

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        max_area = 0
        stack = []  # stores (start_index, height)

        for i in range(len(heights)):
            start = i
            while stack and heights[i] < stack[-1][1]:
                idx, height = stack.pop()
                max_area = max(max_area, height * (i - idx))
                start = idx
            stack.append((start, heights[i]))

        n = len(heights)
        for idx, height in stack:
            max_area = max(max_area, height * (n - idx))

        return max_area
```

- The stack holds `(start_index, height)`. The heights go **up** from bottom to top.
- If the new bar is **shorter** than the top, the top bar cannot go further right. Pop it and calculate its area: `height * (i - idx)`.
- The new bar can reach back to where the popped bar started, so it takes over that `start` (`start = idx`).
- At the end, the bars still in the stack reach all the way to the right end, so their width is `n - idx`.
- **Time:** **O(n)**. Each bar is pushed once and popped at most once.
- **Space:** **O(n)** for the stack.

## Expression evaluation

### Example: Basic Calculator II

```python
class Solution:
    def calculate(self, s: str) -> int:

        stack = []
        i = 0
        op = '+'

        while i < len(s):

            if s[i] == ' ':
                i += 1
                continue

            if s[i] in '+-/*':
                op = s[i]
                i += 1
                continue
            
            num = 0
            while i < len(s) and s[i].isdigit():
                num = num * 10 + int(s[i])
                i += 1

            if op == '+':
                stack.append(num)
            elif op == '-':
                stack.append(-num)
            elif op == '*':
                stack.append(stack.pop() * num)
            elif op == '/':
                stack.append(int(stack.pop()/num))

        
        return sum(stack)
```

- `op` is the **last operator** we saw (it starts as `'+'`). Spaces are skipped.
- Read a whole number digit by digit: `num = num * 10 + int(s[i])`.
- Then use `op` on that number:
  - `+`: push `num`.
  - `-`: push `-num`.
  - `*` and `/`: they bind tighter, so pop the last number, calculate with `num`, and push the result back.
- At the end, `sum(stack)` adds everything up, because all the `-` are already stored as negative numbers.
- `int(a / b)` makes the division truncate toward zero, as the question wants.
- **Time:** **O(n)**. We go through the string once.
- **Space:** **O(n)** for the stack, which can hold up to about `n / 2` numbers.
