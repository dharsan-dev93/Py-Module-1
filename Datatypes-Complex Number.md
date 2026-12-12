# Datatypes - Complex Number Creation in Python

## 🎯 Aim
To read two integers, create a complex number using them, and print the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer for the real part and store it in `a`.
2. Read an integer for the imaginary part and store it in `b`.
3. Create a complex number using `complex(a, b)`.
4. Print the complex number, its real part, and its imaginary part.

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
<img width="1100" height="680" alt="complex_number" src="https://github.com/user-attachments/assets/747e5bcf-96b3-4e76-8867-cf0d288e7c51" />


## Result
Thus, the complex number was created and its real and imaginary parts were displayed successfully.
