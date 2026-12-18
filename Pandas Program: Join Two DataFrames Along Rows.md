# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```python
import pandas as pd

student_data1 = pd.DataFrame({
    'Name': ['Anu', 'Ram'],
    'Marks': [85, 90]
})

student_data2 = pd.DataFrame({
    'Name': ['Ravi', 'Priya'],
    'Marks': [78, 95]
})

df = pd.concat([student_data1, student_data2], axis=0)
print(df)
```

## Output

<img width="1917" height="580" alt="image" src="https://github.com/user-attachments/assets/8ecb1300-ad8d-4458-b49c-74d8a789c194" />
## Result
Thus, the Python program to concatenate two DataFrames row-wise using the pd.concat() function with axis=0 was successfully executed.
