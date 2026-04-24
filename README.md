## Subsets II

## Problem Description
Given an integer array `nums` that may contain duplicates, return all possible subsets (the power set). The solution set must not contain duplicate subsets.

## Solution
The approach uses **backtracking**. To avoid duplicate subsets:
1. **Sort** the input array so identical elements are adjacent.
2. During recursion, if `nums[i] == nums[i-1]` and `i > start`, **skip** the current element to prevent redundant branches.

- **Time Complexity:** $O(n \cdot 2^n)$
- **Space Complexity:** $O(n)$ for the recursion stack.

## Implementation (Java)
```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        Arrays.sort(nums);
        backtrack(res, new ArrayList<>(), nums, 0);
        return res;
    }

    private void backtrack(List<List<Integer>> res, List<Integer> temp, int[] nums, int start) {
        res.add(new ArrayList<>(temp));
        for (int i = start; i < nums.length; i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;
            temp.add(nums[i]);
            backtrack(res, temp, nums, i + 1);
            temp.remove(temp.size() - 1);
        }
    }
}
