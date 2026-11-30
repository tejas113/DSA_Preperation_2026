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
