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
~~~

Add code here
import pandas as pd

student_data1 = {
    'name': ['Anu', 'Bala', 'Charan'],
    'marks': [85, 90, 78]
}

student_data2 = {
    'name': ['Divya', 'Esha', 'Farhan'],
    'marks': [88, 92, 80]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

new_df = pd.concat([df1, df2], axis=0, ignore_index=True)

print(new_df)
~~~

## Output
~~~
     name  marks
0     Anu     85
1    Bala     90
2  Charan     78
3   Divya     88
4    Esha     92
5  Farhan     80
~~~

## Result
The Pandas program successfully joins two DataFrames along rows using pd.concat() and stores the combined data in a new DataFrame.
