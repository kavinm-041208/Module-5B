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
~~~
import pandas as pd
import numpy as np

exam_data = {
    'name': ['Anu', 'Bala', 'Charan', 'Divya', 'Esha'],
    'score': [85.5, 90.0, 78.5, 88.0, 92.5],
    'attempts': [1, 2, 1, 3, 1],
    'qualify': ['yes', 'yes', 'no', 'yes', 'yes']
}

labels = ['a', 'b', 'c', 'd', 'e']

df = pd.DataFrame(exam_data, index=labels)

print(df)
~~~

## Output
~~~
     name  score  attempts qualify
a     Anu   85.5         1     yes
b    Bala   90.0         2     yes
c  Charan   78.5         1      no
d   Divya   88.0         3     yes
e    Esha   92.5         1     yes
~~~

## Result

The Pandas program successfully creates and displays a DataFrame from a dictionary using custom index labels.
