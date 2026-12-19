# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

<img width="647" height="381" alt="Screenshot 2026-12-19 211852" src="https://github.com/user-attachments/assets/d417ef0b-f076-40a1-bbc2-f4513d23682e" />

## Output

<img width="197" height="110" alt="Screenshot 2026-12-19 211858" src="https://github.com/user-attachments/assets/400d0c59-5e62-43b9-a00e-eaf1c2cb59e1" />

## Result
Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions was executed successfully.
