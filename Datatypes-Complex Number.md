# Datatypes - Complex Number Creation in Python

## 🎯 Aim
To read two integers, create a complex number, and display the complex number with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer for the real part and store it in `a`.
2. Read an integer for the imaginary part and store it in `b`.
3. Create a complex number using `complex(a, b)`.
4. Display the complex number.
5. Display its real part using `x.real`.
6. Display its imaginary part using `x.imag`.
7. Stop the program.

## 💻 Program
```python
a = int(input("Enter real part: "))
b = int(input("Enter imaginary part: "))

x = complex(a, b)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## Output
**Sample input:** real part = `4`, imaginary part = `5`

```text
Enter real part: 4
Enter imaginary part: 5
Complex number: (4+5j)
Real part: 4.0
Imaginary part: 5.0
```

![Program and output screenshot](images/complex_number.png)

## Result
Thus, the complex number was created and its real and imaginary parts were displayed successfully.
