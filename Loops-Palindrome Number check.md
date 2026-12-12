## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Programe
<img width="500" height="302" alt="736573165-71f87ef6-3cc6-47ce-9491-a8dfb18ae224" src="https://github.com/user-attachments/assets/30ec3c84-2eee-4a65-973f-4c48472b224e" />

## Output
<img width="285" height="105" alt="736573247-d0bcb945-e6db-4dda-8cc7-c8dc0c843fd1" src="https://github.com/user-attachments/assets/aaff182b-c059-4e1f-a63c-666dc1471b1a" />

## Result
Thus, the Python program to check whether a given number is a palindrome using loops was written and executed successfully, and the output was verified.
