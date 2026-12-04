## 01. Array with All Palindromes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/palindromic-array-1587115620/1)

### Problem Description

**Task:** Given an array arr[] of positive integers. Return true if all the array elements are palindrome otherwise, return false.Examples:Input: arr[] = [111, 222, 333, 444, 555]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 20 is not a palindrome hence the output is false.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-04 23:28:14
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
  public:
    bool isPalinArray(vector<int>& arr) {

        for(int i = 0; i < arr.size(); i++) {

            int n = arr[i];
            int original = n;
            int rev = 0;

            while(n > 0) {
                int digit = n % 10;
                rev = rev * 10 + digit;
                n = n / 10;
            }

            if(original != rev) {
                return false;
            }
        }

        return true;
    }
};
```

*Generated on: 12/4/2026, 11:28:47 PM*