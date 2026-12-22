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

## 🧾 Program
```
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if num == rev:
    print(num, "is a Palindrome")
else:
    print(num, "is not a Palindrome")
```
## Output
<img width="187" height="47" alt="image" src="https://github.com/user-attachments/assets/c8f1a5ac-3385-4264-9b9b-5a232ff14960" /><bar>
<img width="215" height="60" alt="image" src="https://github.com/user-attachments/assets/0095b9dc-ca6e-4109-9ffc-cae0081cda2f" />


## Result
# **OOPS in Python: Palindrome Number Checker**

## **🎯 Aim**

To write a Python program that checks whether a given number is a palindrome using loops.

## **🧠 Algorithm**

1. Get a number from the user.
2. Store the number in a temporary variable.
3. Initialize `rev = 0`.
4. Use a `while` loop to reverse the number.
5. Compare the reversed number with the original number.
6. If both are equal, print palindrome.
7. Otherwise, print not a palindrome.

## **🧾 Program**

```
num = int(input("Enter a number: "))temp = numrev = 0while temp > 0:    rev = (10 * rev) + (temp % 10)    temp = temp // 10if num == rev:    print(num, "is a Palindrome")else:    print(num, "is not a Palindrome")
```

## **📌 Output**

**Example 1:**

```
Enter a number: 121
121 is a Palindrome
```

**Example 2:**

```
Enter a number: 123
123 is not a Palindrome
```

## **✅ Result**

Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed.
