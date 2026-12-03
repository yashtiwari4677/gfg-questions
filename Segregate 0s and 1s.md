## 01. Segregate 0s and 1s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/segregate-0s-and-1s5106/1)

### Problem Description

**Task:** Given an array arr[] consisting of only 0's and 1's. Modify the array in-place to segregate 0s onto the left side and 1s onto the right side of the array. Examples :Input: arr[] = [0, 1, 0, 1, 0, 0, 1, 1, 1, 0]

#### Examples

##### Example 1

- **Output:**
```text
[1, 1]
```
- **Explanation:** There are no 0s in the given array, so the modified array is [1, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-03 21:20:39
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
public:
    void segregate0and1(vector<int>& arr) {
        int left = 0;
        int right = arr.size() - 1;

        while (left < right) {
            if (arr[left] == 0) {
                left++;
            }
            else if (arr[right] == 1) {
                right--;
            }
            else {
                swap(arr[left], arr[right]);
                left++;
                right--;
            }
        }
    }
};
```

*Generated on: 12/3/2026, 9:21:08 PM*