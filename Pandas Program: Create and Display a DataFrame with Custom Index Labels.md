# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```python
import pandas as pd
import numpy as np

exam_data = {
    'name': ['Anu', 'Ram', 'Ravi', 'Priya'],
    'score': [15.5, 12.0, np.nan, 18.0],
    'attempts': [1, 2, 3, 1],
    'qualify': ['yes', 'no', 'no', 'yes']
}

labels = ['a', 'b', 'c', 'd']

df = pd.DataFrame(exam_data, index=labels)
print(df)
```

## Output
<img width="1917" height="580" alt="image" src="https://github.com/user-attachments/assets/5345f98d-4798-4c32-a5f4-edfd33a3a158" />
## Result
Thus, the Python program to create and display a Pandas DataFrame from a dictionary with custom index labels was successfully executed.
