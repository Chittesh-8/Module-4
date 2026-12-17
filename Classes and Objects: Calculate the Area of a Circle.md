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
