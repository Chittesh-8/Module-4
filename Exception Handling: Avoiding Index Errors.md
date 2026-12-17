# 4. Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. In a `try` block, attempt to access `list1[5]`.
3. In the `except IndexError` block, print `"You're out of list range"`.

## 💻 Program
```py
list1=[1, 2, 3]
try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
![Output](images/m4_p4.png)

## Result
Successfully wrote a Python program to handle **IndexError** using try-except.
