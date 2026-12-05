## 01. Equilibrium Point

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/equilibrium-point-1587115620/1)

### Problem Description

**Task:** Given an array of integers arr[], the task is to find the first equilibrium point in the array.
The equilibrium point in an array is an index (0-based indexing) such that the sum of all elements before that index is the same as the sum of elements after it. Return -1 if no such point exists.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 2, 0, 3]Output: 2
```
- **Explanation:** The sum of left of index 2 is 1 + 2 = 3 and sum on right of index 2 is 3.

##### Example 2

- **Input:**
```text
arr[] = [1, 1, 1, 1]Output: -1
```
- **Explanation:** There is no equilibrium index in the array.

##### Example 3

- **Input:**
```text
arr[] = [-7, 1, 5, 2, -4, 3, 0]Output: 3
```
- **Explanation:** The sum of left of index 3 is -7 + 1 + 5 = -1 and sum on right of index 3 is -4 + 3 + 0 = -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-05 21:45:15
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int findEquilibrium(vector<int> &arr) {
        long long total = 0;
        long long leftSum = 0;

        for(int i = 0; i < arr.size(); i++) {
            total += arr[i];
        }

        for(int i = 0; i < arr.size(); i++) {
            total -= arr[i];

            if(leftSum == total) {
                return i;
            }

            leftSum += arr[i];
        }

        return -1;
    }
};
```

*Generated on: 12/5/2026, 9:45:47 PM*