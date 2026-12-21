## Krishna Prasath P (26017238)

# 1. List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python's built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program
```py
numbers = [10, 20, 30, 40, 50]
total = sum(numbers)
print(total)
```

## Output
```
150
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that calculates the **sum of all elements** in a list using the built-in `sum()` function.


# 2. Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words: `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`.
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```py
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)
```

## Output
```
['goal', 'sit']
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses the `re` module to filter out the words that do not contain the letter `'e'`.


# 3. Strings: Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```py
def remove(s):
    n = int(input())
    a = ""
    for i in range(len(s)):
        if i != n:
            a += s[i]
    return a


s = input()
print(remove(s))
```

## Output
Sample run:
```
Python
2
Pyhon
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that accepts a string and removes the character at the given index.


# 4. Strings: Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```py
s = "google"
rev = s[::-1]

if s == rev:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")
```

## Output
```
The string is not a palindrome
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that checks whether the string `"google"` is a **palindrome**. The reversed string is `"elgoog"`, so it is not a palindrome.


# 5. Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```py
x = ('p', 'y', 't', 'h', 'o', 'n', 3, 8)

print('n' in x)
print(8 in x)
```

## Output
```
True
True
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses the `in` operator to check whether the elements `'n'` and `8` exist in a tuple.
