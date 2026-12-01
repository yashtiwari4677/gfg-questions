## 01. Array or List Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/array-traversal/1)

### Problem Description

**Task:** Given an array arr[] of size n that contains integers. Print the elements of the array in a single line with a space between them.Note: Don't add a new line at the end.Examples:Input: arr[] = [54, 43, 2, 1, 5]

#### Examples

##### Example 1

- **Output:**
```text
324 5 2 2
```
- **Explanation:** Just traverse and print the numbers.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-11-27 02:40:16
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
public:
    void arrayTraversal(vector<int>& arr) {
        for(int i = 0; i < arr.size(); i++) {
            cout << arr[i] << " ";
        }
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-11-27 02:23:26
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
public:
    void arrayTraversal(vector<int>& arr) {
        for(int i = 0; i < arr.size(); i++) {
            cout << arr[i] << " ";
        }
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-11-27 02:16:19
- **Status:** Correct
- **Marks:** 1

```cpp
class Solution {
public:
    void arrayTraversal(vector<int>& arr) {
        for(int i = 0; i < arr.size(); i++) {
            cout << arr[i] << " ";
        }
    }
};
```

*Generated on: 12/1/2026, 11:46:54 PM*