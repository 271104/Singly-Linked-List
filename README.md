# Singly Linked List in Python — From Basics to LeetCode

**Date:** 10 December 2026
**Language:** Python 3

---

## 1. What is a singly linked list?

A singly linked list is a chain of **nodes**. Each node stores:

- `data`: the value
- `next`: a reference (pointer) to the next node

The list remembers only the first node, called the **head**. The last node's `next` is `None`.

```
head
 │
 ▼
[100 | •]──►[200 | •]──►[50 | •]──►[20 | None]
```

### Array (Python list) vs linked list

| Feature | Array / Python list | Singly linked list |
|---|---|---|
| Access by index `x[i]` | O(1) | O(n), you must walk from the head |
| Insert / delete at the beginning | O(n), elements shift | O(1) |
| Insert / delete in the middle | O(n) | O(n) to find the spot, O(1) to link |
| Memory | One continuous block | Nodes spread out, each with an extra pointer |
| Size | Fixed or resized | Grows one node at a time |

---

## 2. The Node class

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

---

## 3. The SinglyLinkedList class

```python
class SinglyLinkedList:
    def __init__(self):
        self.head = None

    # Add a node at the end — O(n)
    def append(self, data):
        new_node = Node(data)
        if self.head is None:          # empty list → new node becomes head
            self.head = new_node
            return
        curr = self.head
        while curr.next:               # walk to the last node
            curr = curr.next
        curr.next = new_node

    # Print all values — O(n)
    def traverse(self):
        curr = self.head
        while curr:
            print(curr.data, end=" ")
            curr = curr.next
        print()

    # Insert at a position (0 = beginning) — O(n)
    def insert_at(self, data, position):
        new_node = Node(data)
        if position == 0:
            new_node.next = self.head
            self.head = new_node
            return
        curr = self.head
        for _ in range(position - 1):  # stop at the node BEFORE the position
            if curr is None:
                print("Position out of range")
                return
            curr = curr.next
        if curr is None:
            print("Position out of range")
            return
        new_node.next = curr.next
        curr.next = new_node

    # Remove the first node — O(1)
    def delete_head(self):
        if self.head is None:
            print("List is empty")
            return
        self.head = self.head.next

    # Remove the first node with this value — O(n)
    def delete(self, value):
        if self.head is None:
            print("List is empty")
            return
        if self.head.data == value:
            self.head = self.head.next
            return
        curr = self.head
        while curr.next and curr.next.data != value:
            curr = curr.next
        if curr.next is None:
            print("Value not found")
            return
        curr.next = curr.next.next     # skip over the node to delete it
```

### Test it

```python
sll = SinglyLinkedList()

sll.append(100)
sll.append(200)
sll.append(50)
sll.append(20)
sll.traverse()           # 100 200 50 20

sll.insert_at(43, 0)
sll.traverse()           # 43 100 200 50 20

sll.insert_at(400, 3)
sll.traverse()           # 43 100 200 400 50 20

sll.delete_head()
sll.traverse()           # 100 200 400 50 20

sll.delete(2000)         # Value not found
sll.traverse()           # 100 200 400 50 20
```

---

## 4. How each operation works

### Insert at the beginning

```
new_node.next = head          [43]──►[100]──►[200]...
head = new_node               head now points to 43
```

### Insert in the middle (position 3)

Walk to the node **before** position 3, then relink:

```
Before:  43 ──► 100 ──► 200 ──► 50
                         ▲
                        curr
Step 1:  new_node.next = curr.next      400 ──► 50
Step 2:  curr.next = new_node           200 ──► 400
After:   43 ──► 100 ──► 200 ──► 400 ──► 50
```

> **The order matters.** If you do Step 2 first, you lose the link to `50`.

### Delete a node

Point the previous node past the one being deleted:

```
Before:  100 ──► 200 ──► 400
After:   100 ─────────► 400        (curr.next = curr.next.next)
```

### Time complexity summary

| Operation | Time |
|---|---|
| Insert at head | O(1) |
| Delete head | O(1) |
| Append at end | O(n) (O(1) if you also keep a `tail` pointer) |
| Insert at position | O(n) |
| Delete by value | O(n) |
| Search | O(n) |
| Traverse | O(n) |

---

## 5. Common mistakes

| Mistake | What happens | Fix |
|---|---|---|
| Methods not indented inside the class | `AttributeError: object has no attribute 'append'` | Indent every `def` one level inside `class` |
| Edited the class but didn't re-run the cell (Jupyter) | Old version of the class is still used | Re-run the class cell first |
| Not handling an empty list (`head is None`) | `AttributeError: 'NoneType' object has no attribute ...` | Check `if self.head is None` first |
| Wrong order when relinking | Rest of the list is lost | Set `new_node.next` **before** changing `curr.next` |
| Using `while curr.next` when you need every node | The last node is skipped | Use `while curr` to visit all nodes, `while curr.next` to stop at the last |

---

## 6. Key patterns for LeetCode

### Pattern 1: Dummy node
Create a fake node before the head so you never need special code for the first node.
```python
dummy = ListNode(0)
curr = dummy
# ... build the list with curr.next = ...
return dummy.next
```

### Pattern 2: Two pointers (slow and fast)
`slow` moves 1 step and `fast` moves 2 steps.
- When `fast` reaches the end, `slow` is at the **middle**.
- If `fast` ever meets `slow`, the list has a **cycle**.

### Pattern 3: Reversing links
Keep three pointers: `prev`, `curr`, `next`.
```python
prev = None
curr = head
while curr:
    nxt = curr.next
    curr.next = prev
    prev = curr
    curr = nxt
return prev
```

### LeetCode's node class
LeetCode uses `val` instead of `data`:
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

---

## 7. LeetCode problem: #2 Add Two Numbers

**Problem:** Two numbers are stored as linked lists in reverse order. Add them and return the sum as a linked list.

```
l1 = 2 → 4 → 3     (342)
l2 = 5 → 6 → 4     (465)
ans = 7 → 0 → 8    (807)
```

**Idea:** This is school addition, digit by digit with a carry. Because the digits are reversed, the head is already the ones digit.

```python
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0)
        curr = dummy
        carry = 0

        while l1 or l2 or carry:
            x = l1.val if l1 else 0
            y = l2.val if l2 else 0

            total = x + y + carry
            carry = total // 10
            digit = total % 10

            curr.next = ListNode(digit)
            curr = curr.next

            if l1: l1 = l1.next
            if l2: l2 = l2.next

        return dummy.next
```

| Step | x | y | carry in | total | digit | carry out | Answer so far |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 5 | 0 | 7 | 7 | 0 | 7 |
| 2 | 4 | 6 | 0 | 10 | 0 | 1 | 7 → 0 |
| 3 | 3 | 4 | 1 | 8 | 8 | 0 | 7 → 0 → 8 |

**Key points**
- `while l1 or l2 or carry`: keep going until both lists end **and** no carry is left (5 + 5 = 10 gives `[0, 1]`).
- `total % 10` is the digit and `total // 10` is the carry.
- The dummy node avoids special code for the first node.

**Complexity:** O(max(m, n)) time.

---

## 8. Practice list: linked list problems in order

| # | Problem | Difficulty | Pattern | Status |
|---|---|---|---|---|
| 2 | Add Two Numbers | Medium | Dummy node + carry | ✅ Done |
| 206 | Reverse Linked List | Easy | Reversing links | ☐ |
| 21 | Merge Two Sorted Lists | Easy | Dummy node | ☐ |
| 876 | Middle of the Linked List | Easy | Slow and fast | ☐ |
| 141 | Linked List Cycle | Easy | Slow and fast | ☐ |
| 83 | Remove Duplicates from Sorted List | Easy | Traversal | ☐ |
| 203 | Remove Linked List Elements | Easy | Dummy node | ☐ |
| 234 | Palindrome Linked List | Easy | Middle + reverse | ☐ |
| 160 | Intersection of Two Linked Lists | Easy | Two pointers | ☐ |
| 19 | Remove Nth Node From End of List | Medium | Two pointers with a gap | ☐ |
| 142 | Linked List Cycle II | Medium | Slow and fast | ☐ |
| 328 | Odd Even Linked List | Medium | Relinking | ☐ |
| 92 | Reverse Linked List II | Medium | Reversing links | ☐ |
| 143 | Reorder List | Medium | Middle + reverse + merge | ☐ |
| 25 | Reverse Nodes in k-Group | Hard | Reversing links | ☐ |

**Suggested next problem:** #206 Reverse Linked List. It teaches the reversal pattern used in many other problems.

---

## 9. Tips

1. **Draw it.** Sketch boxes and arrows on paper before writing code.
2. **Always check the edge cases:** an empty list, a list with one node, and changes to the head.
3. **Save a pointer before you break a link** (`nxt = curr.next`), or you'll lose the rest of the list.
4. **Learn one brute-force and one optimized approach** per problem, and focus on the pattern rather than memorizing code.