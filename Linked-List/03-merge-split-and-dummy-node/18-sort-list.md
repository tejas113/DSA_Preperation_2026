# 148. Sort List

**LC 148** · **Source:** LC150 · **Difficulty:** Medium · **Priority:** Stretch · **Pattern:** Merge sort on a list: slow/fast to split, recursion, dummy node + tail to merge

---

## 1. Intuition

Sorting a pile of cards by splitting it in half, sorting each half, and then merging the two sorted halves. A list is perfect for merge sort: you can cut it in the middle by changing one `next`, and merging needs no extra space because you just re-link the nodes.

* `if not head or not head.next: return head` — 0 or 1 node is already sorted; this stops the recursion.
* `slow = head` / `fast = head.next` — `fast` starts one step ahead, so `slow` stops at the **end of the first half**.
* `mid = slow.next` — the start of the second half.
* `slow.next = None` — cut the list in two; without the cut the recursion never ends.
* `left = self.sortList(head)` / `right = self.sortList(mid)` — sort each half.
* `return self._merge(left, right)` — the same dummy + tail merge as Merge Two Sorted Lists (#13).

**Recall:** base case; slow/fast to the end of the first half; cut; sort both halves; merge.

## 2. Approach

* **Idea:** Merge sort. Split the list in the middle, recursively sort each half, then merge the two sorted halves.
* **Data structure / pointers:**
  * `slow`, `fast` — find the end of the first half. `fast` starts at `head.next` so that for an even length the first half is not longer than the second.
  * `mid` — head of the second half.
  * `left`, `right` — the two sorted halves.
  * `dummy`, `curr` — in `_merge`, the fake node before the result and the tail of the merged list.
* **Invariant:** `sortList(h)` always returns the head of a sorted list that contains exactly the nodes of `h`. Both halves are strictly shorter than the original list, so the recursion ends.
* **Edge cases:**
  * Empty list or one node: returned as is (base case).
  * Two nodes: `slow = head`, `fast = head.next`; the loop does not run, so `mid = head.next`; each half is one node.
  * Already sorted, reverse sorted, or all equal values: same work, since merge sort always splits in the middle.
  * Ties in `_merge`: `<=` takes from `l1`, so the sort is stable.
  * Forgetting `slow.next = None`: the first half still points into the second half, and the recursion never ends.

## 3. Code

```python
from typing import Optional


class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next


def build_list(values: list[int]) -> Optional[ListNode]:
    dummy = ListNode(0)
    tail = dummy
    for value in values:
        tail.next = ListNode(value)
        tail = tail.next
    return dummy.next


def to_list(head: Optional[ListNode]) -> list[int]:
    values = []
    while head:
        values.append(head.val)
        head = head.next
    return values


class Solution:

    def sortList(self, head: ListNode | None) -> ListNode | None:
        # Base case: 0 or 1 node is already sorted
        if not head or not head.next:
            return head

        # 1. Use slow and fast pointers to find the end of the first half
        slow = head
        fast = head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        # 2. Split the list into two halves and break the link
        mid = slow.next
        slow.next = None

        # 3. Recursively sort both halves
        left = self.sortList(head)
        right = self.sortList(mid)

        # 4. Merge the two sorted halves
        return self._merge(left, right)

    def _merge(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        dummy = ListNode(0)
        curr = dummy

        while l1 and l2:
            if l1.val <= l2.val:
                curr.next = l1
                l1 = l1.next
            else:
                curr.next = l2
                l2 = l2.next
            curr = curr.next

        curr.next = l1 if l1 else l2
        return dummy.next


if __name__ == "__main__":
    solution = Solution()
    assert to_list(solution.sortList(build_list([4, 2, 1, 3]))) == [1, 2, 3, 4]
    assert to_list(solution.sortList(build_list([-1, 5, 3, 4, 0]))) == [-1, 0, 3, 4, 5]
    assert to_list(solution.sortList(build_list([]))) == []
    assert to_list(solution.sortList(build_list([7]))) == [7]
    assert to_list(solution.sortList(build_list([2, 1]))) == [1, 2]
    assert to_list(solution.sortList(build_list([3, 3, 1, 1]))) == [1, 1, 3, 3]
    print("All tests passed")
```

## 4. Dry Run

`head = 4 → 2 → 1 → 3 → None`.

| Call | List | `slow` ends at | Split | Result |
| --- | --- | --- | --- | --- |
| `sortList(4→2→1→3)` | `4 → 2 → 1 → 3` | `2` | `4 → 2` and `1 → 3` | merge of the two sorted halves |
| `sortList(4→2)` | `4 → 2` | `4` | `4` and `2` | merge `4`, `2` → `2 → 4` |
| `sortList(1→3)` | `1 → 3` | `1` | `1` and `3` | merge `1`, `3` → `1 → 3` |

Final merge of `2 → 4` and `1 → 3`:

| Step | `l1.val` | `l2.val` | Node taken | Merged so far |
| --- | --- | --- | --- | --- |
| 1 | 2 | 1 | `l2` (1) | `1` |
| 2 | 2 | 3 | `l1` (2) | `1 → 2` |
| 3 | 4 | 3 | `l2` (3) | `1 → 2 → 3` |
| End | 4 | `None` | attach rest of `l1` | `1 → 2 → 3 → 4` |

## 5. Complexity

* **Time:** O(n log n) — the list is halved about log n times, and at each level the splitting and merging together touch every node once, which is O(n).
* **Space:** O(log n) — no new nodes are created, but the recursion goes about log n calls deep. (A bottom-up merge sort can reach O(1) space, but it is trickier to write.)

## 6. Recall (30 seconds)

* Base case `not head or not head.next`; `slow = head`, `fast = head.next`, so `slow` ends at the end of the first half.
* `mid = slow.next`, then `slow.next = None` to cut; sort `head` and `mid` recursively.
* Merge with dummy + `curr` (`<=` for ties). Time O(n log n), space O(log n).
