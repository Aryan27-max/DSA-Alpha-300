# Day 26 (Selection Sort from Scratch)

## Week 4: Binary Search Depth + Sorting from Scratch

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Selection Sort) | Find Min in Unsorted Part, Swap to Front + Port to Linked List |
| **Variant 1** | [1337. The K Weakest Rows in a Matrix](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/) | Partial Selection (only k passes) + BS Soldier Count |
| **Variant 2** | [1636. Sort Array by Increasing Frequency](https://leetcode.com/problems/sort-array-by-increasing-frequency/) | Selection Sort with a Custom Compare → Counting by Frequency |

## Learning Objectives

- Implement selection sort from scratch (no .sort(), sorted(), min()).
- Understand why selection sort does O(n^2) comparisons but only O(n) swaps.
- Port it to a linked list - swap data, and pick the min NODE and move it.
- Stop early when you only need the k smallest (partial selection).
- Sort by a custom rule (frequency first, then value).

## Key Takeaway

Selection sort: for every position i, scan the unsorted part, find the smallest, and swap it into position i. Exactly one swap per pass. If you only need the k smallest, just do k passes.


## Core Concept 

```
[64, 25, 12, 22, 11]

i=0: min of [64 25 12 22 11] = 11 → swap with 64 → [11, 25, 12, 22, 64]
i=1: min of [25 12 22 64]    = 12 → swap with 25 → [11, 12, 25, 22, 64]
i=2: min of [25 22 64]       = 22 → swap with 25 → [11, 12, 22, 25, 64]
i=3: min of [25 64]          = 25 → already there
done ✓
```

left part = sorted and FINAL (these are the smallest, in order) 
right part = unsorted, we keep picking its min 

bubble vs selection - 
bubble → swaps every time neighbours are wrong (lots of swaps) 
selection → just remembers the INDEX of the min, swaps once at the end of the pass 

rule for today - no .sort(), sorted(), min(). scan + swap by hand 

## Primary - Question LC 912. Sort an Array (Selection Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions. (selection sort is O(n^2) so it will TLE on big tests - the lesson is the implementation)

Brute Force solution - Swap every time something smaller shows up 

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        n = len(nums)

        for i in range(n):
            for j in range(i + 1, n):
                # Swap immediately - many swaps per pass.
                if nums[j] < nums[i]:
                    nums[i], nums[j] = nums[j], nums[i]

        return nums
```

Time Complexity = O(n^2)
Space Complexity = O(1)
(works, but can do up to O(n^2) swaps)

Optimal solution - Selection sort (remember the min index, one swap per pass)
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        n = len(nums)

        for i in range(n - 1):
            # Find the smallest in nums[i..n-1].
            min_index = i
            for j in range(i + 1, n):
                if nums[j] < nums[min_index]:
                    min_index = j

            # One swap puts it in its final place.
            if min_index != i:
                nums[i], nums[min_index] = nums[min_index], nums[i]

        return nums
```

Time Complexity - O(n^2) comparisons, O(n) swaps
Space Complexity - O(1)

### Port to a Linked List - swap data 

start = first node of the unsorted part 
scan from start to the end for the min node, swap values with start, move start forward 

```
def selection_sort_by_data(head):
    start = head

    while start:
        # Find the min node in start..end.
        min_node = start
        curr = start.next
        while curr:
            if curr.val < min_node.val:
                min_node = curr
            curr = curr.next

        start.val, min_node.val = min_node.val, start.val
        start = start.next

    return head
```

### Port to a Linked List - pick the min NODE and move it 

this is the real lesson - dont touch values, move nodes 
each pass - 
1. find the min node AND the node before it 
2. unlink it from the remaining list 
3. attach it to the tail of a new sorted list 

```
def selection_sort_by_relink(head):
    dummy = ListNode(0)     # head of the sorted list
    tail = dummy

    while head:
        # Find the min node and the node before it.
        prev_min = None
        min_node = head
        prev = head
        curr = head.next
        while curr:
            if curr.val < min_node.val:
                min_node = curr
                prev_min = prev
            prev = curr
            curr = curr.next

        # Unlink the min node from the remaining list.
        if prev_min is None:
            head = head.next
        else:
            prev_min.next = min_node.next

        # Attach it to the sorted list.
        min_node.next = None
        tail.next = min_node
        tail = min_node

    return dummy.next
```

Time Complexity - O(n^2)
Space Complexity - O(1)

## Variant 1 (K Weakest Rows)- Question LC 1337. The K Weakest Rows in a Matrix

LC Question - You are given an m x n binary matrix mat of 1's (soldiers) and 0's (civilians). The soldiers are positioned in front of the civilians (all the 1's appear to the left of all the 0's in each row).
Row i is weaker than row j if it has fewer soldiers, or the same number of soldiers and i < j. Return the indices of the k weakest rows ordered from weakest to strongest.

## Core Concept 

step 1 - strength of every row = (number of soldiers, row index) 
python compares tuples item by item → (2, 0) < (2, 3) < (4, 1) ✓ (handles the tie rule for free) 

step 2 - we only need the k smallest 
selection sort puts the smallest in place after pass 1, second smallest after pass 2 ... 
→ just do k passes, not m (partial selection) 

bonus - every row is 1 1 1 0 0 → soldiers = first index of a 0 → binary search (day 19 F F T T) 

Brute force - Count soldiers with a loop + full selection sort 
```
class Solution:
    def kWeakestRows(self, mat: List[List[int]], k: int) -> List[int]:
        strength = []
        for i in range(len(mat)):
            soldiers = 0
            for cell in mat[i]:
                if cell == 1:
                    soldiers += 1
            strength.append((soldiers, i))

        # Full selection sort.
        m = len(strength)
        for i in range(m - 1):
            min_index = i
            for j in range(i + 1, m):
                if strength[j] < strength[min_index]:
                    min_index = j
            strength[i], strength[min_index] = strength[min_index], strength[i]

        result = []
        for i in range(k):
            result.append(strength[i][1])
        return result
```

Time Complexity - O(m * n + m^2)
Space Complexity - O(m)

Optimal Solution - BS soldier count + only k selection passes 
```
class Solution:
    def kWeakestRows(self, mat: List[List[int]], k: int) -> List[int]:

        def count_soldiers(row):
            # First index where row[i] == 0 (F F F T T).
            lo = 0
            hi = len(row)
            while lo < hi:
                mid = lo + (hi - lo) // 2
                if row[mid] == 0:
                    hi = mid
                else:
                    lo = mid + 1
            return lo

        strength = []
        for i in range(len(mat)):
            strength.append((count_soldiers(mat[i]), i))

        # Partial selection - only k passes.
        result = []
        m = len(strength)
        for i in range(k):
            min_index = i
            for j in range(i + 1, m):
                if strength[j] < strength[min_index]:
                    min_index = j
            strength[i], strength[min_index] = strength[min_index], strength[i]
            result.append(strength[i][1])

        return result
```

Time Complexity - O(m log n + k * m)
Space Complexity - O(m)

## Variant 2 (Sort by Frequency)- Question LC 1636. Sort Array by Increasing Frequency

LC Question - Given an array of integers nums, sort the array in increasing order based on the frequency of the values. If multiple values have the same frequency, sort them in decreasing order.
Return the sorted array.

## Core Concept 

eg [1, 1, 2, 2, 2, 3] → freq 1:2, 2:3, 3:1 → [3, 1, 1, 2, 2, 2] 
eg [2, 3, 1, 3, 2] → freq 2:2, 3:2, 1:1 → [1, 3, 3, 2, 2] (3 and 2 tie → bigger first) 

step 1 - frequency dict by hand (no Counter) 
step 2 - sort with a custom rule - a comes before b if 
- freq[a] < freq[b], OR 
- freq[a] == freq[b] and a > b 

selection sort works with ANY rule - we just change the "is smaller" check 

optimal - values are only -100..100 and n <= 100 
so go freq = 1, 2, 3 ... and for each freq go value 100 → -100 (decreasing) 
append the value freq times → already in the right order, no comparisons at all 

Brute force - Frequency dict + selection sort with a custom rule 
```
class Solution:
    def frequencySort(self, nums: List[int]) -> List[int]:
        freq = {}
        for value in nums:
            if value in freq:
                freq[value] += 1
            else:
                freq[value] = 1

        def comes_before(a, b):
            if freq[a] != freq[b]:
                return freq[a] < freq[b]
            return a > b

        n = len(nums)
        for i in range(n - 1):
            best = i
            for j in range(i + 1, n):
                if comes_before(nums[j], nums[best]):
                    best = j
            nums[i], nums[best] = nums[best], nums[i]

        return nums
```

Time Complexity - O(n^2)
Space Complexity - O(n)

Optimal Solution - Counting by frequency (values -100..100)
```
class Solution:
    def frequencySort(self, nums: List[int]) -> List[int]:
        # count[value + 100] = frequency of value
        count = [0] * 201
        for value in nums:
            count[value + 100] += 1

        result = []
        n = len(nums)

        for f in range(1, n + 1):
            # Same frequency -> bigger values first.
            for value in range(100, -101, -1):
                if count[value + 100] == f:
                    for _ in range(f):
                        result.append(value)

        return result
```

Time Complexity - O(n * 201) → constant 201, so O(n) for this problem's limits
Space Complexity - O(201)
