# Day 30 (Counting Sort — Sort Without Comparing)

## Week 5: Sorting Consolidation — Quick Sort + Counting Sort

## Problems

| Type | Problem | Main Concept |
|---|---|---|
| **Primary** | [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) (implement Counting Sort) | Count Array with Offset (min..max) + Stable Prefix-sum Version |
| **Variant 1** | [451. Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) | Frequency Dict → Bucket by Frequency |
| **Variant 2** | [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Pick Max k Times → Bucket Sort (O(n)) |

## Learning Objectives

- Sort without a single comparison by counting how many times each value appears.
- Handle negative numbers with an offset (value - min).
- Know when counting sort is good (small range k) and when it's bad (huge range).
- Write the stable version with prefix sums (base for radix sort later).
- Use "buckets indexed by frequency" to beat O(n log n) for top-k problems.

## Key Takeaway

If values live in a small range, don't compare them - count them. count[v] = how many times v appears, then walk v from small to big and write each one count[v] times. O(n + k) where k is the range.


## Core Concept 

every sort so far compared elements (a < b ?) 
comparison sorts can never beat O(n log n) 
counting sort doesnt compare at all → O(n + k) 

```
nums = [4, 2, 2, 8, 3, 3, 1]

count (index = value):
value:  1  2  3  4  5  6  7  8
count:  1  2  2  1  0  0  0  1

walk 1 → 8, write each value count times:
[1, 2, 2, 3, 3, 4, 8] ✓
```

negative numbers? cant use a negative index 
→ find min and max, store value v at index v - min 
size of count = max - min + 1 

when NOT to use it - 
nums = [1, 1000000000] → count array of size 10^9 for 2 numbers ✗ 
LC 912 range is -5 * 10^4 .. 5 * 10^4 → only 10^5 slots → perfect 

rule for today - no .sort(), no Counter. build the count array manually 

## Primary - Question LC 912. Sort an Array (Counting Sort)

LC Question - Given an array of integers nums, sort the array in ascending order and return it.
You must solve the problem without using any built-in functions in O(nlog(n)) time complexity and with the smallest space complexity possible. (counting sort beats this with O(n + k) because the value range is small)

Brute Force solution - Comparison sort (day 27 insertion sort)

```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        for i in range(1, len(nums)):
            key = nums[i]
            j = i - 1
            while j >= 0 and nums[j] > key:
                nums[j + 1] = nums[j]
                j -= 1
            nums[j + 1] = key
        return nums
```

Time Complexity = O(n^2) (TLE)
Space Complexity = O(1)

Optimal solution - Counting sort with offset 
```
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
        if not nums:
            return nums

        # Find the range.
        lo = nums[0]
        hi = nums[0]
        for value in nums:
            if value < lo:
                lo = value
            if value > hi:
                hi = value

        # count[value - lo] = how many times value appears
        count = [0] * (hi - lo + 1)
        for value in nums:
            count[value - lo] += 1

        # Write every value back, smallest first.
        i = 0
        for index in range(len(count)):
            for _ in range(count[index]):
                nums[i] = index + lo
                i += 1

        return nums
```

Time Complexity - O(n + k) (k = max - min + 1)
Space Complexity - O(k)

### Stable version (prefix sums) 

the version above just writes numbers, it forgets which original element was which 
for sorting records by a key (eg students by marks) we need STABLE = equal keys keep their order 
(radix sort is built on this) 

trick - 
1. count like before 
2. prefix sum (oct day 4 running sum!) → count[v] = how many elements are <= v 
   = the position right AFTER the last v in the output 
3. walk the input from the END, place each element at count[v] - 1, then count[v] -= 1 
   (walking from the end keeps equal values in original order) 

```
def stable_counting_sort(nums):
    if not nums:
        return nums

    lo = nums[0]
    hi = nums[0]
    for value in nums:
        if value < lo:
            lo = value
        if value > hi:
            hi = value

    count = [0] * (hi - lo + 1)
    for value in nums:
        count[value - lo] += 1

    # Running sum - count[i] = number of elements <= i + lo.
    for i in range(1, len(count)):
        count[i] += count[i - 1]

    output = [0] * len(nums)
    for i in range(len(nums) - 1, -1, -1):
        value = nums[i]
        count[value - lo] -= 1
        output[count[value - lo]] = value

    return output
```

Time Complexity - O(n + k)
Space Complexity - O(n + k)

## Variant 1 (Sort Characters By Frequency)- Question LC 451. Sort Characters By Frequency

LC Question - Given a string s, sort it in decreasing order based on the frequency of the characters. The frequency of a character is the number of times it appears in the string.
Return the sorted string. If there are multiple answers, return any of them.

## Core Concept 

eg "tree" → e:2, t:1, r:1 → "eert" (or "eetr") 

step 1 - frequency dict by hand (no Counter) 
step 2 - order the characters by frequency, biggest first 

bucket idea - a frequency can only be 1 .. len(s) 
so make buckets[f] = list of chars that appear exactly f times 
walk f from len(s) down to 1 → already in decreasing frequency, no comparisons 

```
"tree" → freq {t:1, r:1, e:2}
buckets[1] = [t, r]
buckets[2] = [e]
f=4,3 empty → f=2: "ee" → f=1: "t", "r" → "eetr" ✓
```

Brute force - Frequency dict + pick the most frequent char again and again 
```
class Solution:
    def frequencySort(self, s: str) -> str:
        freq = {}
        for ch in s:
            if ch in freq:
                freq[ch] += 1
            else:
                freq[ch] = 1

        result = []
        while freq:
            # Find the char with the highest count left.
            best = None
            for ch in freq:
                if best is None or freq[ch] > freq[best]:
                    best = ch

            result.append(best * freq[best])
            del freq[best]

        return "".join(result)
```

Time Complexity - O(n + d^2) (d = number of distinct chars)
Space Complexity - O(n)

Optimal Solution - Bucket by frequency 
```
class Solution:
    def frequencySort(self, s: str) -> str:
        freq = {}
        for ch in s:
            if ch in freq:
                freq[ch] += 1
            else:
                freq[ch] = 1

        # buckets[f] = chars that appear exactly f times
        buckets = []
        for _ in range(len(s) + 1):
            buckets.append([])
        for ch in freq:
            buckets[freq[ch]].append(ch)

        result = []
        for f in range(len(s), 0, -1):
            for ch in buckets[f]:
                result.append(ch * f)

        return "".join(result)
```

Time Complexity - O(n)
Space Complexity - O(n)

## Variant 2 (Top K Frequent)- Question LC 347. Top K Frequent Elements

LC Question - Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
Follow up - your algorithm's time complexity must be better than O(n log n).

## Core Concept 

same bucket idea as V1 
1. freq dict 
2. buckets[f] = numbers appearing f times 
3. walk f from n down to 1, collect numbers till we have k 

```
nums = [1, 1, 1, 2, 2, 3], k = 2
freq {1:3, 2:2, 3:1}
buckets[3] = [1], buckets[2] = [2], buckets[1] = [3]
f=6,5,4 empty → f=3: take 1 → f=2: take 2 → have k=2 → [1, 2] ✓
```

no sorting, no heapq → O(n) beats the O(n log n) follow up 

Brute force - Freq dict + pick the max k times 
```
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        freq = {}
        for value in nums:
            if value in freq:
                freq[value] += 1
            else:
                freq[value] = 1

        result = []
        for _ in range(k):
            best = None
            for value in freq:
                if best is None or freq[value] > freq[best]:
                    best = value
            result.append(best)
            del freq[best]

        return result
```

Time Complexity - O(n * k)
Space Complexity - O(n)

Optimal Solution - Bucket sort by frequency 
```
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        freq = {}
        for value in nums:
            if value in freq:
                freq[value] += 1
            else:
                freq[value] = 1

        buckets = []
        for _ in range(len(nums) + 1):
            buckets.append([])
        for value in freq:
            buckets[freq[value]].append(value)

        result = []
        for f in range(len(nums), 0, -1):
            for value in buckets[f]:
                result.append(value)
                if len(result) == k:
                    return result

        return result
```

Time Complexity - O(n)
Space Complexity - O(n)
