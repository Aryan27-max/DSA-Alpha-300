# Day 25 (Bubble Sort from Scratch)

## Week 4: Binary Search Depth + Sorting from Scratch

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Bubble Sort) | Nested Loop Swap → Early Exit + Port to Linked List |
| **Variant 1** | [905. Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/) | Bubble Sort with a Predicate → Two Pointer |
| **Variant 2** | [1051. Height Checker](https://leetcode.com/problems/height-checker/) | Bubble Sort a Copy + Compare → Counting (Day 30 preview) |

## Learning Objectives

- Implement bubble sort from scratch (no .sort(), no sorted()).
- Understand why the biggest element "bubbles" to the end after every pass.
- Add the early-exit optimization (stop when a pass makes no swap).
- Port bubble sort to a singly linked list - by swapping data AND by re-linking nodes.
- Sort by a custom rule (a predicate) instead of plain numbers.

## Key Takeaway

Bubble sort compares neighbours and swaps them if they're in the wrong order. After pass 1 the biggest is at the end, after pass 2 the second biggest is in place ... If a whole pass makes zero swaps, the array is already sorted - stop early.


## Core Concept 

from today you can call YOUR OWN sort functions, but never python's .sort() / sorted() 

bubble sort - walk the array, compare arr[j] and arr[j+1], swap if left > right 

```
[5, 1, 4, 2, 8]

pass 1:  5>1 swap → [1,5,4,2,8]
         5>4 swap → [1,4,5,2,8]
         5>2 swap → [1,4,2,5,8]
         5<8 ok   → [1,4,2,5,8]    8 is in its final place
pass 2:  [1,2,4,5,8]               5 is in its final place
pass 3:  no swaps → already sorted → stop early ✓
```

after pass i, the last i elements are done → inner loop only goes till n - i - 1 

note - LC 912 has big inputs (5 * 10^4) so bubble sort will TLE there 
thats fine - todays lesson is the implementation. merge sort on day 28 passes 912 

rule for today - no .sort(), no sorted(), nested loops only 

## Primary - Question LC 912. Sort an Array (Bubble Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions.

Brute Force solution - Plain bubble sort (always does all passes)

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        n = len(nums)

        for i in range(n):
            # Last i elements are already in place.
            for j in range(n - i - 1):
                if nums[j] > nums[j + 1]:
                    nums[j], nums[j + 1] = nums[j + 1], nums[j]

        return nums
```

Time Complexity = O(n^2) always (even if the array is already sorted)
Space Complexity = O(1)

Optimal solution - Bubble sort with early exit 
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        n = len(nums)

        for i in range(n):
            swapped = False

            for j in range(n - i - 1):
                if nums[j] > nums[j + 1]:
                    nums[j], nums[j + 1] = nums[j + 1], nums[j]
                    swapped = True

            # No swaps in a full pass = sorted.
            if not swapped:
                break

        return nums
```

Time Complexity - O(n^2) worst, O(n) best (already sorted)
Space Complexity - O(1)

### Port to a Linked List - swap data 

same idea, but instead of j and j+1 we use curr and curr.next 
end marks where the sorted part starts (everything from end onwards is done) 

```
def bubble_sort_by_data(head):
    end = None

    while head is not None and head.next is not end:
        swapped = False
        curr = head

        while curr.next is not end:
            if curr.val > curr.next.val:
                # Just swap the values.
                curr.val, curr.next.val = curr.next.val, curr.val
                swapped = True
            curr = curr.next

        # curr is the last node of this pass - it is in its final place.
        end = curr
        if not swapped:
            break

    return head
```

### Port to a Linked List - re-link nodes 

sometimes you are NOT allowed to touch values (like day 14 V1) 
swapping two neighbours (curr, nxt) after prev - same 3 lines as swap pairs 
```
prev → curr → nxt → rest     becomes     prev → nxt → curr → rest
```
dummy in front because the head itself might move 

```
def bubble_sort_by_relink(head):
    dummy = ListNode(0, head)
    end = None

    while dummy.next is not end:
        prev = dummy
        curr = dummy.next
        swapped = False

        while curr.next is not end:
            nxt = curr.next
            if curr.val > nxt.val:
                # prev -> nxt -> curr -> rest
                curr.next = nxt.next
                nxt.next = curr
                prev.next = nxt

                # curr moved one step right, prev is now nxt.
                prev = nxt
                swapped = True
            else:
                prev = curr
                curr = nxt

        # curr is the biggest of this pass.
        end = curr
        if not swapped:
            break

    return dummy.next
```

Time Complexity - O(n^2)
Space Complexity - O(1)

## Variant 1 (Sort Array By Parity)- Question LC 905. Sort Array By Parity

LC Question - Given an integer array nums, move all the even integers at the beginning of the array followed by all the odd integers. Return any array that satisfies this condition.

## Core Concept 

this is bubble sort but "bigger" means something different 
rule - odd should come after even 
so swap neighbours when left is ODD and right is EVEN 

```
[3, 1, 2, 4]
3 odd, 1 odd   → ok
1 odd, 2 even  → swap → [3, 2, 1, 4]
1 odd, 4 even  → swap → [3, 2, 4, 1]
next pass ... → [2, 4, 3, 1] ✓
```

optimal is oct two pointer - write pointer for the next even spot (oct day 30 move zeroes echo) 

Brute force - Bubble sort with a predicate 
```
class Solution:
    def sortArrayByParity(self, nums: List[int]) -> List[int]:
        n = len(nums)

        for i in range(n):
            swapped = False
            for j in range(n - i - 1):
                # Wrong order = odd before even.
                if nums[j] % 2 == 1 and nums[j + 1] % 2 == 0:
                    nums[j], nums[j + 1] = nums[j + 1], nums[j]
                    swapped = True
            if not swapped:
                break

        return nums
```

Time Complexity - O(n^2)
Space Complexity - O(1)

Optimal Solution - Two pointer (write pointer for evens)
```
class Solution:
    def sortArrayByParity(self, nums: List[int]) -> List[int]:
        write = 0

        for read in range(len(nums)):
            if nums[read] % 2 == 0:
                # Put the even number at the next even spot.
                nums[write], nums[read] = nums[read], nums[write]
                write += 1

        return nums
```

Time Complexity - O(n)
Space Complexity - O(1)

## Variant 2 (Height Checker)- Question LC 1051. Height Checker

LC Question - Students are asked to stand in non-decreasing order of heights. You are given an integer array heights representing the current order. Let expected be the sorted order.
Return the number of indices where heights[i] != expected[i].

## Core Concept 

1. make a SORTED copy (expected) - with our own bubble sort 
2. count positions where heights[i] != expected[i] 

dont sort heights itself - we need the original order to compare 
copy with a loop (or heights[:] - slicing a list is a primitive, not a library) 

optimal - heights are only 1..100 
so instead of comparing and swapping, COUNT how many of each height there are 
then rebuild expected by walking heights 1 → 100 
this is counting sort (day 30 preview) → O(n + 100) 

Brute force - Bubble sort a copy, then compare 
```
class Solution:
    def heightChecker(self, heights: List[int]) -> int:
        expected = []
        for h in heights:
            expected.append(h)

        # Bubble sort the copy.
        n = len(expected)
        for i in range(n):
            swapped = False
            for j in range(n - i - 1):
                if expected[j] > expected[j + 1]:
                    expected[j], expected[j + 1] = expected[j + 1], expected[j]
                    swapped = True
            if not swapped:
                break

        mismatches = 0
        for i in range(n):
            if heights[i] != expected[i]:
                mismatches += 1

        return mismatches
```

Time Complexity - O(n^2)
Space Complexity - O(n)

Optimal Solution - Counting (heights are 1..100)
```
class Solution:
    def heightChecker(self, heights: List[int]) -> int:
        # count[h] = how many students have height h
        count = [0] * 101
        for h in heights:
            count[h] += 1

        mismatches = 0
        current_height = 1

        for h in heights:
            # Skip heights that are used up.
            while count[current_height] == 0:
                current_height += 1

            # current_height is what should stand here.
            if h != current_height:
                mismatches += 1
            count[current_height] -= 1

        return mismatches
```

Time Complexity - O(n + 100)
Space Complexity - O(100)
