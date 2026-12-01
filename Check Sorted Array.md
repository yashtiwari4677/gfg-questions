## 01. Check Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1)

### Problem Description

**Task:** Given an array arr[], check whether it is sorted in non-decreasing order. Return true if it is sorted otherwise false.Examples:Input: arr[] = [10, 20, 30, 40, 50]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** The given array is not sorted.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 23:39:31
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
public:
    bool isSorted(vector<int>& nums) {

        for(int i = 1; i < nums.size(); i++) {

            if(nums[i] < nums[i - 1]) {
                return false;
            }
        }

        return true;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-01 23:39:24
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
public:
    bool isSorted(vector<int>& nums) {

        for(int i = 1; i < nums.size(); i++) {

            if(nums[i] < nums[i - 1]) {
                return false;
            }
        }

        return true;
    }
};
```

*Generated on: 12/1/2026, 11:40:07 PM*