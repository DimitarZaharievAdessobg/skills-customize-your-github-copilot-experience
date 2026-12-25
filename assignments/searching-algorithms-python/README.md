# 📘 Assignment: Searching Algorithms in Python

## 🎯 Objective

Implement linear and binary search algorithms to find values in lists and compare how efficiently they work.

## 📝 Tasks

### 🛠️ Implement Linear Search

#### Description
Create a function that examines list elements from left to right until it finds the target value.

#### Requirements
Completed program should:

- Define a `linear_search(items, target)` function.
- Return the index of the target when it is found.
- Return `-1` when the target is not present.
- Work with unsorted lists.
- Example usage:
  ```python
  print(linear_search([8, 3, 7, 2, 9], 7))  # 2
  print(linear_search([8, 3, 7, 2, 9], 5))  # -1
  ```

### 🛠️ Implement Binary Search

#### Description
Create a function that repeatedly divides a sorted list in half to locate the target value.

#### Requirements
Completed program should:

- Define a `binary_search(sorted_items, target)` function.
- Use a loop or recursion to reduce the search range.
- Return the index of the target when it is found.
- Return `-1` when the target is not present.
- Assume the input list is sorted in ascending order.
- Example usage:
  ```python
  print(binary_search([2, 3, 7, 8, 9], 8))  # 3
  print(binary_search([2, 3, 7, 8, 9], 5))  # -1
  ```

### 🛠️ Compare Search Performance

#### Description
Demonstrate the algorithms with small example lists and summarize their performance characteristics.

#### Requirements
Completed program should:

- Test both functions with a value found near the end of the list.
- Test both functions with a value that is not present.
- Explain that linear search has `O(n)` time complexity.
- Explain that binary search has `O(log n)` time complexity on sorted data.
