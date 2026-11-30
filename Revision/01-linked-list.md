# Linked List — Revision Notes

## General tips

- **Draw the diagram first**, then write code. Seeing the arrows makes the pointer moves obvious.
- **Whenever you get a linked list problem, read it fully, then think which of these ways suits best:**
  - reversing it
  - cycle detection
  - connection modification
  - merging
- **Complexity (important):** in linked list, the time complexity is mostly **O(n)** and the space complexity is mostly **O(1)**, unless you create a hash map (for example, deep copy).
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

---
---

# Quick Glance Codes

*(Not part of the revision notes above. Just the code, for a quick look.)*

## Copy List with Random Pointer

```python
class Solution:

    def copyRandomList(self, head: "Optional[Node]") -> "Optional[Node]":
        # Mapping old_node -> copy_node, including None -> None for boundary handling
        oldToCopy = {None: None}

        # Pass 1: Instantiate all cloned nodes without wiring pointers
        cur = head
        while cur:
            copy = Node(cur.val)
            oldToCopy[cur] = copy
            cur = cur.next

        # Pass 2: Connect next and random pointers using the hash map
        cur = head
        while cur:
            copy = oldToCopy[cur]
            copy.next = oldToCopy[cur.next]
            copy.random = oldToCopy[cur.random]
            cur = cur.next

        return oldToCopy[head]
```

## LRU Cache

```python
class Node:

    def __init__(self, key: int = 0, value: int = 0):
        self.key = key
        self.value = value
        self.prev = None
        self.next = None


class LRUCache:

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> Node

        # Dummy head and tail nodes
        self.head = Node()
        self.tail = Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: Node) -> None:
        """Remove an existing node from the doubly linked list."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_tail(self, node: Node) -> None:
        """Add a node right before the dummy tail (Most Recently Used position)."""
        prev_node = self.tail.prev
        prev_node.next = node
        node.prev = prev_node
        node.next = self.tail
        self.tail.prev = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        # Move node to the tail (MRU)
        self._remove(node)
        self._add_to_tail(node)
        return node.value

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            # Remove existing node from DLL
            self._remove(self.cache[key])

        new_node = Node(key, value)
        self.cache[key] = new_node
        self._add_to_tail(new_node)

        if len(self.cache) > self.capacity:
            # Evict least recently used node (node right after dummy head)
            lru_node = self.head.next
            self._remove(lru_node)
            del self.cache[lru_node.key]


if __name__ == "__main__":
    # LeetCode example
    lru = LRUCache(2)
    lru.put(1, 1)
    lru.put(2, 2)
    assert lru.get(1) == 1
    lru.put(3, 3)  # evicts key 2
    assert lru.get(2) == -1
    lru.put(4, 4)  # evicts key 1
    assert lru.get(1) == -1
    assert lru.get(3) == 3
    assert lru.get(4) == 4

    # Capacity 1
    one = LRUCache(1)
    one.put(1, 10)
    one.put(2, 20)
    assert one.get(1) == -1
    assert one.get(2) == 20

    # Updating an existing key refreshes it and replaces the value
    upd = LRUCache(2)
    upd.put(1, 1)
    upd.put(2, 2)
    upd.put(1, 100)  # key 1 is now the newest
    upd.put(3, 3)  # evicts key 2, not key 1
    assert upd.get(2) == -1
    assert upd.get(1) == 100
    print("All tests passed")
```
