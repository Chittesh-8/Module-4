# 3. Dictionary-Python Program to Sort a Dictionary by Keys and Values

## 🎯 Aim
To write a Python program that sorts a dictionary's keys and values in alphabetical order.

## 🧠 Algorithm
1. Define a dictionary with key-value pairs.
2. Sort by keys using `dict(sorted(d.items()))`.
3. Sort by values using `dict(sorted(d.items(), key=lambda item: item[1]))`.
4. Display the original and sorted dictionaries.

## 💻 Program
```py
d={'banana': 3, 'apple': 4, 'pear': 1, 'orange': 2}
print("Original:", d)
print("Sorted by Keys:", dict(sorted(d.items())))
print("Sorted by Values:", dict(sorted(d.items(), key=lambda item: item[1])))
```

## Output
![Output](images/m4_p3.png)

## Result
Successfully wrote a Python program to sort a dictionary by keys and values.
