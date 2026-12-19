# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program

```python
with open("story.txt", "r") as file:
    count = 0
    for line in file:
        if line and line[0] != 'T':
            count += 1

print("Number of lines not starting with 'T':", count)
```

## Output

![Output Screenshot](outputs/count_lines_not_starting_with_t.png)

Sample `story.txt`:
```text
The sun rises in the east.
A boy is playing outside.
There is a playground nearby.
An aeroplane is flying in the sky.
Today is a fine day.
```

```text
Number of lines not starting with 'T': 2
```

## Result

Thus, the Python program to count the number of lines in `story.txt` not starting with `'T'` was executed successfully and the output was verified.
