# Day 29 (Quick Sort — Lomuto + Hoare)

## Week 5: Sorting Consolidation — Quick Sort + Counting Sort

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Quick Sort) | Lomuto Partition → Hoare Partition (middle pivot) + Port to Linked List |
| **Variant 1** | [75. Sort Colors](https://leetcode.com/problems/sort-colors/) | 3-way Partition (Dutch National Flag) |
| **Variant 2** | [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Full Sort → Quickselect (only recurse into one side) |

## Learning Objectives

- Write BOTH Lomuto and Hoare partition by hand.
- Understand why the pivot ends in its final sorted position.
- See the worst case (sorted input / all equal) and how pivot choice fixes it.
- Do a 3-way partition (< pivot, == pivot, > pivot) in one pass.
- Use partition to find the k-th element without sorting everything (quickselect).

## Key Takeaway

Quick sort = pick a pivot, partition so everything smaller is on its left and bigger on its right, then sort both sides recursively. Merge sort does the work while COMBINING, quick sort does the work while SPLITTING (partition).


## Core Concept 

partition - 
pick a pivot, rearrange the array so - 
```
[ ... smaller than pivot ... | pivot | ... bigger than pivot ... ]
```
now the pivot is in its FINAL place, never moves again 
recurse on the left part and the right part 

Lomuto partition (pivot = last element) - 
i = where the next smaller element should go 
walk j from lo to hi-1, if nums[j] < pivot → swap into i, i += 1 
at the end swap pivot into i 

```
[3, 6, 2, 5, 1, 4]   pivot = 4
j=0: 3 < 4 → swap to i=0 → i=1
j=1: 6     → skip
j=2: 2 < 4 → swap with 6 → [3, 2, 6, 5, 1, 4] i=2
j=3: 5     → skip
j=4: 1 < 4 → swap with 6 → [3, 2, 1, 5, 6, 4] i=3
put pivot at i=3 → [3, 2, 1, 4, 6, 5]
                            ↑ final place
```

Hoare partition (pivot = middle element) - 
two pointers from both ends 
i moves right till it finds something >= pivot 
j moves left till it finds something <= pivot 
swap them, repeat till they cross 
fewer swaps than lomuto, and handles lots of duplicates much better 

worst case - 
lomuto with last pivot on an already sorted array → every partition splits n into (n-1) + 0 → O(n^2) 
middle pivot + hoare fixes the sorted case and the all-equal case 
(no random library allowed this month, so we use the middle) 

rule for today - no .sort(), write both partition variants 

## Primary - Question LC 912. Sort an Array (Quick Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions in O(nlog(n)) time complexity and with the smallest space complexity possible.

Brute Force solution - Quick sort with Lomuto partition (last element pivot)

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:

        def partition(lo, hi):
            pivot = nums[hi]
            i = lo   # next spot for a smaller element

            for j in range(lo, hi):
                if nums[j] < pivot:
                    nums[i], nums[j] = nums[j], nums[i]
                    i += 1

            # Pivot goes right after all the smaller elements.
            nums[i], nums[hi] = nums[hi], nums[i]
            return i

        def quick_sort(lo, hi):
            if lo >= hi:
                return
            p = partition(lo, hi)
            quick_sort(lo, p - 1)
            quick_sort(p + 1, hi)

        quick_sort(0, len(nums) - 1)
        return nums
```

Time Complexity = O(n log n) average, O(n^2) worst (sorted input, all equal values → TLE on LC 912)
Space Complexity = O(log n) average stack, O(n) worst

Optimal solution - Quick sort with Hoare partition (middle pivot)
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:

        def partition(lo, hi):
            pivot = nums[lo + (hi - lo) // 2]
            i = lo - 1
            j = hi + 1

            while True:
                # Move i right till something >= pivot.
                i += 1
                while nums[i] < pivot:
                    i += 1

                # Move j left till something <= pivot.
                j -= 1
                while nums[j] > pivot:
                    j -= 1

                # Pointers crossed - j is the split point.
                if i >= j:
                    return j

                nums[i], nums[j] = nums[j], nums[i]

        def quick_sort(lo, hi):
            if lo >= hi:
                return
            p = partition(lo, hi)
            # With Hoare, p stays in the LEFT part.
            quick_sort(lo, p)
            quick_sort(p + 1, hi)

        quick_sort(0, len(nums) - 1)
        return nums
```

Time Complexity - O(n log n) average
Space Complexity - O(log n) (recursion stack)

### Port to a Linked List - partition into 3 lists 

day 17 V1 partition list is basically the partition step 
pivot = head value, split into less / equal / greater (3 dummies), sort less and greater, join 

```
def quick_sort_list(head):
    if head is None or head.next is None:
        return head

    pivot = head.val
    less = ListNode(0)
    equal = ListNode(0)
    greater = ListNode(0)
    lt = less
    eq = equal
    gt = greater

    curr = head
    while curr:
        if curr.val < pivot:
            lt.next = curr
            lt = curr
        elif curr.val == pivot:
            eq.next = curr
            eq = curr
        else:
            gt.next = curr
            gt = curr
        curr = curr.next

    # Close all three lists.
    lt.next = None
    eq.next = None
    gt.next = None

    sorted_less = quick_sort_list(less.next)
    sorted_greater = quick_sort_list(greater.next)

    # Join: sorted_less -> equal -> sorted_greater
    eq.next = sorted_greater
    if sorted_less is None:
        return equal.next

    tail = sorted_less
    while tail.next:
        tail = tail.next
    tail.next = equal.next
    return sorted_less
```

## Variant 1 (Sort Colors)- Question LC 75. Sort Colors

LC Question - Given an array nums with n objects colored red, white, or blue (0, 1, 2), sort them in-place so that objects of the same color are adjacent, in the order red, white, and blue.
You must solve this problem without using the library's sort function. Follow up - one pass with only constant extra space?

## Core Concept 

this is a 3-way partition with pivot = 1 
```
[ 0 0 0 | 1 1 1 | ? ? ? ? | 2 2 2 ]
          low     mid       high
```

3 pointers - 
- low → next spot for a 0 
- mid → current element we are looking at 
- high → next spot for a 2 (from the right) 

- nums[mid] == 0 → swap with low, low++, mid++ 
- nums[mid] == 1 → already fine, mid++ 
- nums[mid] == 2 → swap with high, high-- (DONT move mid, the swapped-in value is not checked yet) 

stop when mid > high 

Brute force - Count 0s, 1s, 2s, then rewrite (2 passes, counting sort preview)
```
class Solution:
    def sortColors(self, nums: List[int]) -> None:
        count = [0, 0, 0]
        for value in nums:
            count[value] += 1

        i = 0
        for color in range(3):
            for _ in range(count[color]):
                nums[i] = color
                i += 1
```

Time Complexity - O(n) (2 passes)
Space Complexity - O(1)

Optimal Solution - Dutch national flag (1 pass)
```
class Solution:
    def sortColors(self, nums: List[int]) -> None:
        low = 0
        mid = 0
        high = len(nums) - 1

        while mid <= high:
            if nums[mid] == 0:
                nums[low], nums[mid] = nums[mid], nums[low]
                low += 1
                mid += 1
            elif nums[mid] == 1:
                mid += 1
            else:
                # Don't move mid - the new nums[mid] is unchecked.
                nums[mid], nums[high] = nums[high], nums[mid]
                high -= 1
```

Time Complexity - O(n) (1 pass)
Space Complexity - O(1)

## Variant 2 (Kth Largest)- Question LC 215. Kth Largest Element in an Array

LC Question - Given an integer array nums and an integer k, return the kth largest element in the array. Note that it is the kth largest element in the sorted order, not the kth distinct element.
Can you solve it without sorting?

## Core Concept 

k-th largest = the element at index n - k after sorting ascending 

brute - sort everything (our own quick sort), return nums[n - k] 

quickselect - after ONE partition we know the pivot's final index p 
- p == target → done 
- target < p → answer is on the left, IGNORE the right 
- target > p → answer is on the right, IGNORE the left 

we only go into ONE side → n + n/2 + n/4 + ... = 2n → O(n) average 

LC 215 has tests with tons of duplicate values → normal lomuto quickselect gets O(n^2) 
so use the 3-way partition from V1 (< pivot, == pivot, > pivot) 
if target lands inside the == part → the pivot is the answer 

Brute force - Sort with our own quick sort, pick index n - k 
```
class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:

        def partition(lo, hi):
            pivot = nums[lo + (hi - lo) // 2]
            i = lo - 1
            j = hi + 1
            while True:
                i += 1
                while nums[i] < pivot:
                    i += 1
                j -= 1
                while nums[j] > pivot:
                    j -= 1
                if i >= j:
                    return j
                nums[i], nums[j] = nums[j], nums[i]

        def quick_sort(lo, hi):
            if lo >= hi:
                return
            p = partition(lo, hi)
            quick_sort(lo, p)
            quick_sort(p + 1, hi)

        quick_sort(0, len(nums) - 1)
        return nums[len(nums) - k]
```

Time Complexity - O(n log n)
Space Complexity - O(log n)

Optimal Solution - Quickselect with 3-way partition 
```
class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
        target = len(nums) - k   # index in ascending order
        lo = 0
        hi = len(nums) - 1

        while lo <= hi:
            pivot = nums[lo + (hi - lo) // 2]

            # Dutch flag partition of nums[lo..hi].
            low = lo
            mid = lo
            high = hi
            while mid <= high:
                if nums[mid] < pivot:
                    nums[low], nums[mid] = nums[mid], nums[low]
                    low += 1
                    mid += 1
                elif nums[mid] > pivot:
                    nums[mid], nums[high] = nums[high], nums[mid]
                    high -= 1
                else:
                    mid += 1

            # nums[low..high] are all equal to pivot.
            if target < low:
                hi = low - 1
            elif target > high:
                lo = high + 1
            else:
                return pivot

        return -1
```

Time Complexity - O(n) average
Space Complexity - O(1)
