# Day 27 (Insertion Sort from Scratch)

## Week 4: Binary Search Depth + Sorting from Scratch

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Insertion Sort) | Swap Backwards → Shift + Insert (+ Binary Insertion) |
| **Variant 1** | [147. Insertion Sort List](https://leetcode.com/problems/insertion-sort-list/) | Insertion Sort on a Linked List with a Dummy Head |
| **Variant 2** | [1356. Sort Integers by The Number of 1 Bits](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits/) | Insertion Sort with a Custom Key (Day 3 bit count) |

## Learning Objectives

- Implement insertion sort by shifting (not swapping) - no .sort(), sorted(), bisect.insort().
- Understand why insertion sort is O(n) on nearly sorted input.
- Use your own binary search (Day 19/20) to find the insert position.
- Do the classic Insertion Sort List with the dummy-head trick.
- Sort by a computed key and precompute it once instead of in every compare.

## Key Takeaway

Insertion sort = how you sort playing cards in your hand. Take the next card, slide it left past every bigger card, drop it in the gap. The left part is always sorted. On an almost sorted array each card moves only a little → close to O(n).


## Core Concept 

```
[5, 2, 4, 6, 1, 3]

i=1 key=2: 5 > 2 shift → [_, 5, 4, 6, 1, 3] → drop 2 → [2, 5, 4, 6, 1, 3]
i=2 key=4: 5 > 4 shift, 2 < 4 stop → [2, 4, 5, 6, 1, 3]
i=3 key=6: 5 < 6 stop → no change
i=4 key=1: shift 6, 5, 4, 2 → [1, 2, 4, 5, 6, 3]
i=5 key=3: shift 6, 5, 4 → [1, 2, 3, 4, 5, 6] ✓
```

swap vs shift - 
swapping = 3 writes every step (a, b = b, a) 
shifting = save key once, move the bigger ones right by 1 (1 write each), drop key once at the end 

stable - equal values keep their original order (we only shift if nums[j] > key, not >=) 

rule for today - no .sort(), sorted(), bisect.insort(). shift and insert by hand 

## Primary - Question LC 912. Sort an Array (Insertion Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions. (insertion sort is O(n^2) worst case so it will TLE on big random tests - the lesson is the implementation)

Brute Force solution - Swap backwards (like bubbling the new element left)

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        for i in range(1, len(nums)):
            j = i
            # Swap left while the left neighbour is bigger.
            while j > 0 and nums[j - 1] > nums[j]:
                nums[j - 1], nums[j] = nums[j], nums[j - 1]
                j -= 1

        return nums
```

Time Complexity = O(n^2) worst, O(n) best
Space Complexity = O(1)

Optimal solution - Shift + insert 
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        for i in range(1, len(nums)):
            key = nums[i]
            j = i - 1

            # Shift every bigger element one step right.
            while j >= 0 and nums[j] > key:
                nums[j + 1] = nums[j]
                j -= 1

            # Drop key into the gap.
            nums[j + 1] = key

        return nums
```

Time Complexity - O(n^2) worst, O(n) best (nearly sorted)
Space Complexity - O(1)

### Binary insertion (uses your BS!) 

the left part nums[0..i-1] is sorted → we can binary search where key goes 
use "first index where nums[mid] > key" (upper bound) so equal values stay in order (stable) 

this cuts COMPARISONS to O(n log n), but we still shift → still O(n^2) moves 

```
def binary_insertion_sort(nums):
    for i in range(1, len(nums)):
        key = nums[i]

        # First index in nums[0..i-1] with value > key.
        lo = 0
        hi = i
        while lo < hi:
            mid = lo + (hi - lo) // 2
            if nums[mid] > key:
                hi = mid
            else:
                lo = mid + 1

        # Shift nums[lo..i-1] right by one.
        j = i
        while j > lo:
            nums[j] = nums[j - 1]
            j -= 1

        nums[lo] = key

    return nums
```

## Variant 1 (Insertion Sort List)- Question LC 147. Insertion Sort List

LC Question - Given the head of a singly linked list, sort the list using insertion sort, and return the sorted list's head.

## Core Concept 

on a LL we cant walk backwards to shift 
so we walk FORWARD from a dummy to find where the node goes 

dummy → [sorted part] ... and curr = next node to insert 
- find prev = last node in sorted part with value <= curr.val 
- insert curr after prev 

speed trick - keep last_sorted (tail of the sorted part) 
if curr.val >= last_sorted.val → curr is already in place, just extend the sorted part 
→ an already sorted list becomes O(n) 

```
dummy → 1 → 3 → 5 → [2] → 4
last_sorted = 5, curr = 2 → 2 < 5 → need to insert
walk from dummy: 1 <= 2 → prev = 1, 3 > 2 stop
unlink 2:  5 → 4
insert:    1 → 2 → 3
dummy → 1 → 2 → 3 → 5 → 4
```

Brute force - Copy values, insertion sort the array, write back 
```
class Solution:
    def insertionSortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        values = []
        curr = head
        while curr:
            values.append(curr.val)
            curr = curr.next

        for i in range(1, len(values)):
            key = values[i]
            j = i - 1
            while j >= 0 and values[j] > key:
                values[j + 1] = values[j]
                j -= 1
            values[j + 1] = key

        curr = head
        for value in values:
            curr.val = value
            curr = curr.next

        return head
```

Time Complexity - O(n^2)
Space Complexity - O(n)

Optimal Solution - Dummy head + last_sorted shortcut (move nodes, not values)
```
class Solution:
    def insertionSortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if head is None:
            return head

        dummy = ListNode(0, head)
        last_sorted = head
        curr = head.next

        while curr:
            if last_sorted.val <= curr.val:
                # Already in the right place - grow the sorted part.
                last_sorted = curr
            else:
                # Find the node after which curr belongs.
                prev = dummy
                while prev.next.val <= curr.val:
                    prev = prev.next

                # Unlink curr and insert it after prev.
                last_sorted.next = curr.next
                curr.next = prev.next
                prev.next = curr

            curr = last_sorted.next

        return dummy.next
```

Time Complexity - O(n^2) worst, O(n) if already sorted
Space Complexity - O(1)

## Variant 2 (Sort by 1 Bits)- Question LC 1356. Sort Integers by The Number of 1 Bits

LC Question - You are given an integer array arr. Sort the integers in the array in ascending order by the number of 1's in their binary representation and in case of two or more integers have the same number of 1's you have to sort them in ascending order.
Return the array after sorting it.

## Core Concept 

eg [0, 1, 2, 3, 4, 5, 6, 7, 8] 
bits  0  1  1  2  1  2  2  3  1 
→ [0, 1, 2, 4, 8, 3, 5, 6, 7] 

the key of every number = (number of 1 bits, the number itself) 
compare keys as tuples → handles the tie rule automatically 

number of 1 bits = day 3 V1 Brian Kernighan (n & (n-1)) - no bin(n).count('1') 

brute - recompute the bit count inside every comparison 
optimal - compute the key ONCE per number, then insertion sort the keys 

Brute force - Insertion sort, count bits on every compare 
```
class Solution:
    def sortByBits(self, arr: List[int]) -> List[int]:

        def bits(n):
            count = 0
            while n:
                n = n & (n - 1)
                count += 1
            return count

        for i in range(1, len(arr)):
            key = arr[i]
            j = i - 1
            # Bit counts recomputed again and again.
            while j >= 0 and (bits(arr[j]), arr[j]) > (bits(key), key):
                arr[j + 1] = arr[j]
                j -= 1
            arr[j + 1] = key

        return arr
```

Time Complexity - O(n^2 * 32)
Space Complexity - O(1)

Optimal Solution - Precompute keys once, then insertion sort 
```
class Solution:
    def sortByBits(self, arr: List[int]) -> List[int]:

        def bits(n):
            count = 0
            while n:
                n = n & (n - 1)
                count += 1
            return count

        # (bit count, value) for every number - computed once.
        keys = []
        for value in arr:
            keys.append((bits(value), value))

        for i in range(1, len(keys)):
            key = keys[i]
            j = i - 1
            while j >= 0 and keys[j] > key:
                keys[j + 1] = keys[j]
                j -= 1
            keys[j + 1] = key

        result = []
        for pair in keys:
            result.append(pair[1])
        return result
```

Time Complexity - O(n * 32 + n^2)
Space Complexity - O(n)
