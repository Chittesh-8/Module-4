## CHITTESH R (26018514)

# 1. Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user using a class `cse` and method `mech`.

## 🧠 Algorithm
1. Take the radius of the circle as input from the user.
2. Create a class named `cse`.
3. Define the method `mech` to calculate `Area = pi * r^2`.
4. Create an object of the class and call the method with the radius value.

## 💻 Program
```py
import math
class cse:
    def mech(self, r):
        area=math.pi*r*r
        print("Area of circle:", round(area, 2))

r=float(input())
obj=cse()
obj.mech(r)
```

## Output
![Output](images/m4_p1.png)

## Result
Successfully wrote a Python program using classes and objects to calculate the **area of a circle**.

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

# 5. File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in `story.txt` that do **not** start with `'T'`.

## 🧠 Algorithm
1. Open `story.txt` in read mode.
2. Initialize `count = 0`.
3. Iterate through each line; if `line[0] != 'T'`, increment `count`.
4. Print `count`.

## 💻 Program
```py
with open("story.txt", "r") as f:
    count=0
    for line in f:
        if line[0] != 'T':
            count+=1
print("Number of lines not starting with 'T':", count)
```

## Output
![Output](images/m4_p5.png)

## Result
Successfully wrote a Python program to count lines in `story.txt` not starting with `'T'`.
