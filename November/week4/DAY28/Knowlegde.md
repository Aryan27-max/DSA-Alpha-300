# Day 28 (Merge Sort — Divide + Conquer)

## Week 4: Binary Search Depth + Sorting from Scratch

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Merge Sort) | Recursive Split + Merge (slicing → index-based with one buffer) |
| **Variant 1** | [148. Sort List](https://leetcode.com/problems/sort-list/) | Merge Sort on a Linked List = Middle (Day 10) + Merge (Day 12) |
| **Variant 2** | [493. Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) | Count Pairs Inside the Merge Step |

## Learning Objectives

- Implement merge sort recursively (no .sort(), sorted(), heapq.merge()).
- Understand divide and conquer: split, solve halves, combine.
- See why it's O(n log n): log n levels, O(n) merge work per level.
- Port it to a linked list by reusing Day 10 (middle) and Day 12 (merge).
- Use the "both halves are sorted" moment to count pairs fast.

## Key Takeaway

Merge sort = split the array in half, sort each half (recursively), then merge two sorted halves with two pointers (Oct Day 11 / Nov Day 12). Every level of splitting does O(n) work and there are only log n levels → O(n log n) every single time.


## Core Concept 

```
             [38, 27, 43, 3, 9, 82, 10]
              /                     \
       [38, 27, 43]            [3, 9, 82, 10]
        /       \                /         \
     [38]    [27, 43]        [3, 9]     [82, 10]
              /   \           /  \        /   \
           [27]  [43]       [3]  [9]   [82]  [10]

merge back up:
     [38]    [27, 43]        [3, 9]     [10, 82]
       [27, 38, 43]            [3, 9, 10, 82]
             [3, 9, 10, 27, 38, 43, 82]  ✓
```

recursion - 
Base case - 0 or 1 element → already sorted 
recursive case - sort left half, sort right half, merge them 

merge = the exact two pointer we did on day 12 (but on arrays) 

why O(n log n) - 
halving n till 1 takes log n levels 
at every level all n elements get merged once → n * log n 

rule for today - no .sort(), sorted(), heapq.merge(). build the recursive split + merge 

## Primary - Question LC 912. Sort an Array (Merge Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions in O(nlog(n)) time complexity and with the smallest space complexity possible.

Brute Force solution - Merge sort with slicing (easy to read, creates new lists every call)

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        # Base case - 0 or 1 element.
        if len(nums) <= 1:
            return nums

        mid = len(nums) // 2
        left = self.sortArray(nums[:mid])
        right = self.sortArray(nums[mid:])

        # Merge two sorted lists (day 12 idea).
        merged = []
        i = 0
        j = 0
        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                merged.append(left[i])
                i += 1
            else:
                merged.append(right[j])
                j += 1

        # One side is done - copy the rest of the other.
        while i < len(left):
            merged.append(left[i])
            i += 1
        while j < len(right):
            merged.append(right[j])
            j += 1

        return merged
```

Time Complexity = O(n log n)
Space Complexity = O(n log n) total allocations (new slices at every level)

### to tackle this we use indexes + one temp buffer 

instead of slicing (copying) we pass lo and hi 
and we reuse ONE temp list of size n for every merge 

small trick - if nums[mid] <= nums[mid + 1], the two halves are already in order → skip the merge 

Optimal solution - Index-based merge sort 
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        temp = [0] * len(nums)

        def merge_sort(lo, hi):
            if lo >= hi:
                return

            mid = lo + (hi - lo) // 2
            merge_sort(lo, mid)
            merge_sort(mid + 1, hi)

            # Halves already in order - nothing to merge.
            if nums[mid] <= nums[mid + 1]:
                return

            # Merge nums[lo..mid] and nums[mid+1..hi] into temp.
            i = lo
            j = mid + 1
            k = lo
            while i <= mid and j <= hi:
                if nums[i] <= nums[j]:
                    temp[k] = nums[i]
                    i += 1
                else:
                    temp[k] = nums[j]
                    j += 1
                k += 1

            while i <= mid:
                temp[k] = nums[i]
                i += 1
                k += 1
            while j <= hi:
                temp[k] = nums[j]
                j += 1
                k += 1

            # Copy the merged part back.
            for x in range(lo, hi + 1):
                nums[x] = temp[x]

        merge_sort(0, len(nums) - 1)
        return nums
```

Time Complexity - O(n log n)
Space Complexity - O(n) (one buffer) + O(log n) (recursion stack)

## Variant 1 (Sort List)- Question LC 148. Sort List

LC Question - Given the head of a linked list, return the list after sorting it in ascending order.
Follow up - can you sort the linked list in O(n log n) time?

## Core Concept 

merge sort is PERFECT for linked lists 
- split in half → day 10 fast / slow 
- merge two sorted lists → day 12 (no extra buffer needed, just re-wire!) 

for the split we want the FIRST middle (so a 2 node list splits into 1 + 1) 
→ start fast at head.next 

```
4 → 2 → 1 → 3
split:  4 → 2   |   1 → 3
sort:   2 → 4   |   1 → 3
merge:  1 → 2 → 3 → 4 ✓
```

(bubble / selection / insertion on a LL are all O(n^2) - this is the one that passes LC 148) 

Brute force - Copy to array, merge sort the array, write back 
```
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        values = []
        curr = head
        while curr:
            values.append(curr.val)
            curr = curr.next

        def merge_sort(arr):
            if len(arr) <= 1:
                return arr
            mid = len(arr) // 2
            left = merge_sort(arr[:mid])
            right = merge_sort(arr[mid:])
            merged = []
            i = 0
            j = 0
            while i < len(left) and j < len(right):
                if left[i] <= right[j]:
                    merged.append(left[i])
                    i += 1
                else:
                    merged.append(right[j])
                    j += 1
            while i < len(left):
                merged.append(left[i])
                i += 1
            while j < len(right):
                merged.append(right[j])
                j += 1
            return merged

        values = merge_sort(values)

        curr = head
        for value in values:
            curr.val = value
            curr = curr.next
        return head
```

Time Complexity - O(n log n)
Space Complexity - O(n)

Optimal Solution - Merge sort on the list itself 
```
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # Base case - 0 or 1 node.
        if head is None or head.next is None:
            return head

        # 1. Split at the first middle (day 10).
        slow = head
        fast = head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None

        # 2. Sort both halves.
        left = self.sortList(head)
        right = self.sortList(second)

        # 3. Merge (day 12).
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next
        tail.next = left if left else right

        return dummy.next
```

Time Complexity - O(n log n)
Space Complexity - O(log n) (recursion stack)

## Variant 2 (Reverse Pairs)- Question LC 493. Reverse Pairs

LC Question - Given an integer array nums, return the number of reverse pairs in the array.
A reverse pair is a pair (i, j) where 0 <= i < j < nums.length and nums[i] > 2 * nums[j].

## Core Concept 

brute - check every pair → O(n^2) → TLE for 5 * 10^4 

merge sort trick - 
during merge_sort, right before merging, we have 
- left half sorted 
- right half sorted 
- every left index < every right index (i < j is guaranteed) 

because both halves are sorted, for each i in the left we move a pointer j in the right 
while nums[i] > 2 * nums[j] → j += 1 
j never goes back (next left value is bigger, so it beats at least the same right values) 
→ counting is O(n) per merge, just like merging 

```
left = [3, 5]   right = [1, 2]
i=3: 3 > 2*1 ✓, 3 > 2*2 ✗ → 1 pair
i=5: (j already past 1) 5 > 2*2 ✓ → 2 pairs
total 3 for this merge
```

total = pairs inside left + pairs inside right + pairs across (counted at the merge) 

Brute force - Check every pair 
```
class Solution:
    def reversePairs(self, nums: List[int]) -> int:
        count = 0
        n = len(nums)
        for i in range(n):
            for j in range(i + 1, n):
                if nums[i] > 2 * nums[j]:
                    count += 1
        return count
```

Time Complexity - O(n^2) (TLE)
Space Complexity - O(1)

Optimal Solution - Merge sort + count before merging 
```
class Solution:
    def reversePairs(self, nums: List[int]) -> int:
        temp = [0] * len(nums)

        def sort_and_count(lo, hi):
            if lo >= hi:
                return 0

            mid = lo + (hi - lo) // 2
            count = sort_and_count(lo, mid) + sort_and_count(mid + 1, hi)

            # Count cross pairs - both halves are sorted now.
            j = mid + 1
            for i in range(lo, mid + 1):
                while j <= hi and nums[i] > 2 * nums[j]:
                    j += 1
                count += j - (mid + 1)

            # Normal merge.
            i = lo
            j = mid + 1
            k = lo
            while i <= mid and j <= hi:
                if nums[i] <= nums[j]:
                    temp[k] = nums[i]
                    i += 1
                else:
                    temp[k] = nums[j]
                    j += 1
                k += 1
            while i <= mid:
                temp[k] = nums[i]
                i += 1
                k += 1
            while j <= hi:
                temp[k] = nums[j]
                j += 1
                k += 1
            for x in range(lo, hi + 1):
                nums[x] = temp[x]

            return count

        return sort_and_count(0, len(nums) - 1)
```

Time Complexity - O(n log n)
Space Complexity - O(n)
