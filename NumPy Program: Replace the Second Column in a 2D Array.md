# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```python
import numpy as np

r = int(input())
c = int(input())

a = np.array(list(map(int, input().split()))).reshape(r, c)
b = np.array(list(map(int, input().split())))

a = np.delete(a, 1, axis=1)
a = np.insert(a, 1, b, axis=1)

print(a)
```


## Output
<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/daa70d3a-e89b-4062-9b07-5dd31552b1de" />
## Result
Thus, the NumPy program to replace the second column of a 2D array using np.delete() and np.insert() was successfully implemented.
