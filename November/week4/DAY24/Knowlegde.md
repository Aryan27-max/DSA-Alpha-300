# Day 24 (Two Separate BS — Lower + Upper Bound)

## Week 4: Binary Search Depth + Sorting from Scratch

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [34. Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | lower_bound(target) and lower_bound(target + 1) - 1 |
| **Variant 1** | [153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | BS Comparing mid with hi (find the rotation point) |
| **Variant 2** | [2529. Maximum Count of Positive Integer and Negative Integer](https://leetcode.com/problems/maximum-count-of-positive-integer-and-negative-integer/) | Counting with Lower Bounds (count = right bound - left bound) |

## Learning Objectives

- Reuse the Day 20 lower_bound function instead of writing new BS logic.
- Get the last position as "first position of the next bigger value, minus 1".
- Count how many times a value appears in O(log n).
- Find the rotation point (minimum) of a rotated sorted array.
- Count elements in a range (negatives / positives) with two bounds.

## Key Takeaway

Don't write a new binary search for every problem. With one lower_bound function: first = lower_bound(t), last = lower_bound(t + 1) - 1, count = last - first + 1. That's it.


## Core Concept 

```
nums = [5, 7, 7, 8, 8, 10], target = 8
index:  0  1  2  3  4   5

lower_bound(8) = first index with value >= 8 → 3   (first 8)
lower_bound(9) = first index with value >= 9 → 5   (first thing after the 8s)
last 8 = 5 - 1 = 4
answer [3, 4] ✓
```

why target + 1? the values are integers so "first value >= target + 1" = "first value > target" 
(this is basically upper_bound / bisect_right) 

if target is not there - lower_bound(target) lands on something that is not target (or on n) → [-1, -1] 

rule for today - no bisect_left + bisect_right (thats just importing the answer) 

## Primary - Question LC 34. Find First and Last Position of Element in Sorted Array

LC Question - Given an array of integers nums sorted in non-decreasing order, find the starting and ending position of a given target value. If target is not found in the array, return [-1, -1].
You must write an algorithm with O(log n) runtime complexity.

Brute Force solution - Linear scan 

```
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        first = -1
        last = -1

        for i in range(len(nums)):
            if nums[i] == target:
                if first == -1:
                    first = i
                last = i

        return [first, last]
```

Time Complexity = O(n)
Space Complexity = O(1)

Optimal solution - Day 20 lower bound, used twice 
```
class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:

        def lower_bound(value):
            lo = 0
            hi = len(nums)
            while lo < hi:
                mid = lo + (hi - lo) // 2
                if nums[mid] >= value:
                    hi = mid
                else:
                    lo = mid + 1
            return lo

        first = lower_bound(target)

        # Target is not in the array.
        if first == len(nums) or nums[first] != target:
            return [-1, -1]

        # Last target = one before the first value bigger than target.
        last = lower_bound(target + 1) - 1

        return [first, last]
```

Time Complexity - O(log n)
Space Complexity - O(1)

## Variant 1 (Min in Rotated Array)- Question LC 153. Find Minimum in Rotated Sorted Array

LC Question - Suppose an array of length n sorted in ascending order is rotated between 1 and n times. Given the sorted rotated array nums of unique elements, return the minimum element of this array.
You must write an algorithm that runs in O(log n) time.

## Core Concept 

eg [3, 4, 5, 1, 2] → min 1 (the rotation point) 

compare mid with hi (the last element of the window) - 
- nums[mid] > nums[hi] → the drop (rotation point) is AFTER mid → lo = mid + 1 
- nums[mid] < nums[hi] → mid..hi is sorted, the min is mid or before → hi = mid 

```
[3, 4, 5, 1, 2]
lo=0 hi=4 mid=2 → 5 > 2 → lo = 3
lo=3 hi=4 mid=3 → 1 < 2 → hi = 3
lo == hi = 3 → nums[3] = 1 ✓
```

why compare with hi and not lo? 
if the array is not rotated at all eg [1, 2, 3, 4, 5], nums[lo] <= nums[mid] doesnt tell us which side the min is on 
comparing with hi always works 

Brute force - Linear scan 
```
class Solution:
    def findMin(self, nums: List[int]) -> int:
        smallest = nums[0]
        for value in nums:
            if value < smallest:
                smallest = value
        return smallest
```

Time Complexity - O(n)
Space Complexity - O(1)

Optimal Solution - BS comparing with hi 
```
class Solution:
    def findMin(self, nums: List[int]) -> int:
        lo = 0
        hi = len(nums) - 1

        while lo < hi:
            mid = lo + (hi - lo) // 2

            if nums[mid] > nums[hi]:
                # The drop is on the right of mid.
                lo = mid + 1
            else:
                # mid..hi is sorted - min is mid or to the left.
                hi = mid

        return nums[lo]
```

Time Complexity - O(log n)
Space Complexity - O(1)

## Variant 2 (Count Pos / Neg)- Question LC 2529. Maximum Count of Positive Integer and Negative Integer

LC Question - Given an array nums sorted in non-decreasing order, return the maximum between the number of positive integers and the number of negative integers. Note that 0 is neither positive nor negative.
Follow up - can you solve the problem in O(log(n)) time complexity?

## Core Concept 

this is the "count occurrences" idea from the PDF, but for a range of values 

```
nums = [-3, -2, -1, 0, 0, 1, 2]
index:   0   1   2  3  4  5  6

lower_bound(0) = 3 → indexes 0..2 are negative → 3 negatives
lower_bound(1) = 5 → indexes 5..6 are positive → 7 - 5 = 2 positives
answer max(3, 2) = 3 ✓
```

negatives = lower_bound(0) 
positives = n - lower_bound(1) 
the zeros sit in between and are ignored automatically 

Brute force - Count with a loop 
```
class Solution:
    def maximumCount(self, nums: List[int]) -> int:
        negatives = 0
        positives = 0

        for value in nums:
            if value < 0:
                negatives += 1
            elif value > 0:
                positives += 1

        return negatives if negatives > positives else positives
```

Time Complexity - O(n)
Space Complexity - O(1)

Optimal Solution - Two lower bounds 
```
class Solution:
    def maximumCount(self, nums: List[int]) -> int:

        def lower_bound(value):
            lo = 0
            hi = len(nums)
            while lo < hi:
                mid = lo + (hi - lo) // 2
                if nums[mid] >= value:
                    hi = mid
                else:
                    lo = mid + 1
            return lo

        negatives = lower_bound(0)
        positives = len(nums) - lower_bound(1)

        return negatives if negatives > positives else positives
```

Time Complexity - O(log n)
Space Complexity - O(1)
