# 2. Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with key-value pairs.
2. Define a function `merge()` that merges them using the `**` unpacking operator.
3. Call `merge()` and print the merged dictionary.

## 💻 Program
```py
dict1={'a': 10, 'b': 8}
dict2={'d': 6, 'c': 4}
def merge(d1, d2):
    return {**d1, **d2}
print(merge(dict1, dict2))
```

## Output
![Output](images/m4_p2.png)

## Result
Successfully wrote a Python program to merge **two dictionaries**.
