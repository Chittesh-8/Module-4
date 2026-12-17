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
