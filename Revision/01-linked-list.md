# Linked List — Revision Notes

## General tips

- **Draw the diagram first**, then write code. Seeing the arrows makes the pointer moves obvious.
- **Whenever you get a linked list problem, read it fully, then think which of these ways suits best:**
  - reversing it
  - cycle detection
  - connection modification
  - merging
- **Usual base case:**
  ```python
  if not head or not head.next:
      return head
  ```
  (empty list or a single node: nothing to do.)

---

## 1. Reversal and Rewiring

### Common template for reversing

```python
def reverseList(head):
    prev, curr = None, head
    while curr:
        nxt = curr.next          # save the rest BEFORE overwriting
        curr.next = prev         # point backward
        prev = curr              # prev: fully reversed part so far
        curr = nxt               # curr: the untouched rest
    return prev
```

- `prev` = the part already reversed.
- `curr` = the part not touched yet.
- Always save `nxt` first, or you lose the rest of the list.

### Rotating a list by k

Two ways:

1. **Two passes**
   - Pass 1: find the length `n`.
   - Work out `n - k` (the new tail position).
   - Pass 2: walk there and cut and reconnect.
2. **Fast and slow pointers**
   - Move `fast` k steps ahead, then move both together until `fast` reaches the end.
   - `slow` is now at the new tail, so cut and reconnect there.

---

## 2. Fast and Slow Pointers

### General template (middle of the list and cycle detection)

```python
def hasCycle(head) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next                    # 1 step
        fast = fast.next.next               # 2 steps
        if slow == fast:                    # identity comparison: they met inside a loop
            return True
    return False                            # fast hit the end: no loop
```

- `slow` moves 1 step, `fast` moves 2 steps.
- **Cycle detection:** if they meet, there is a loop. If `fast` reaches the end, there is no loop.
- **Middle of the list:** same loop without the meeting check. When `fast` reaches the end, `slow` is at the middle.

### Finding the starting element of the cycle

```python
def detectCycle(head):
    slow = fast = head
    while fast and fast.next:                # phase 1: find a meeting point inside the loop
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            break
    else:
        return None                          # fast hit the end: no loop
    slow = head                              # phase 2: restart one walker at the head
    while slow != fast:                      # both move 1 step; they meet at the loop's start
        slow = slow.next
        fast = fast.next
    return slow
```

- **Phase 1:** run the normal slow/fast loop until they meet inside the loop. If `fast` hits the end, there is no loop, so return `None`.
- **Phase 2:** put `slow` back at `head`, and leave `fast` at the meeting point. Move both 1 step at a time.
- The place where they meet again is the start of the cycle.

### When you need the length (one pass vs two passes)

- If you iterate once to **count the length**, and then do the reordering, it takes **two passes**.
- If you want it in **one pass**, think of the **slow and fast pointer** approach.

### Template for reordering a linked list

```python
while second:
    tmp1, tmp2 = first.next, second.next
    first.next = second
    second.next = tmp1
    first, second = tmp1, tmp2
```

- This is the last step. Before it: find the middle with slow/fast, then reverse the second half.
- `first` = walker on the first half, `second` = walker on the reversed second half.
- Each round: save both next nodes (`tmp1`, `tmp2`), link `first → second → tmp1`, then move both walkers forward.

### Palindrome linked list

1. Find the middle (slow/fast).
2. Reverse the elements after the middle.
3. Check one by one: compare the first half with the reversed second half.

### Finding a duplicate number (no extra space, so no hash map)

- When the question asks for a duplicate number **without using extra space** (like a hash map), think of the array as a **linked list**.
- Move dynamically along the indexes: from index `i`, the next step is `nums[i]`.
- Then use the **fast and slow pointer** approach (the same two phases as finding the start of a cycle).

---

## 3. Merge, Split and Dummy Node

### Template for merging two sorted linked lists

```python
def mergeTwoLists(list1, list2):
    dummy = ListNode(0)
    curr = dummy
    while list1 and list2:
        if list1.val <= list2.val:        # <=, so equal values keep list1's first (stable)
            curr.next = list1
            list1 = list1.next
        else:
            curr.next = list2
            list2 = list2.next
        curr = curr.next
    curr.next = list1 if list1 else list2  # attach whatever is left, in one step
    return dummy.next
```

- `dummy` is a fake node in front, so the head never needs a special case.
- `curr` is the tail of the merged list. Each round, attach the smaller node to `curr.next`, then move `curr`.
- When one list runs out, attach the rest of the other list in one step.
- Return `dummy.next`.
