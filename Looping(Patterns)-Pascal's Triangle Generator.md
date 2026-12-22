# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
n = int(input("Enter the number of rows: "))

for i in range(n):
    for j in range(n - i - 1):
        print(" ", end="")

    num = 1

    for j in range(i + 1):
        print(num, end=" ")
        num = num * (i - j) // (j + 1)

    print()
    ```

## Sample Output
<img width="270" height="195" alt="image" src="https://github.com/user-attachments/assets/8fbf4dcb-2a82-4b58-a719-bd9cd17e2846" />

## Result
# **Looping (Patterns) – Pascal's Triangle Generator in Python**

## **🎯 Aim**

To write a Python program that generates Pascal's Triangle using numbers. The number of rows is accepted from the user.

## **🧠 Algorithm**

1. Start the program.
2. Get the number of rows from the user.
3. Use a `for` loop to generate each row.
4. Print spaces to form a triangle.
5. Calculate each number using the combination formula.
6. Display Pascal's Triangle.
7. Stop the program.

## **🧪 Program**

```
n = int(input("Enter the number of rows: "))for i in range(n):    for j in range(n - i - 1):        print(" ", end="")    num = 1    for j in range(i + 1):        print(num, end=" ")        num = num * (i - j) // (j + 1)    print()
```

## **📌 Sample Output**

```
Enter the number of rows: 5

    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

## **✅ Result**

Thus, the Python program to generate Pascal's Triangle using looping patterns was successfully executed, and the required output was obtained.
