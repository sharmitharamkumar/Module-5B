# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```python
import numpy as np

r = int(input())
c = int(input())

a = np.array(list(map(int, input().split()))).reshape(r, c)
b = np.sort(a, axis=0)

print("Original Array:")
print(a)
print("Column-wise Sorted Array:")
print(b)
```

## Output
<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/e9856779-7d94-4a82-b466-3b299f8286d9" />
## Result
Thus, the NumPy program to sort the elements of a 2D array column-wise in ascending order using np.sort() with axis=0 was successfully implemented.
