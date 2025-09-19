# grading-system
This is a simple Python program that assigns a grade based on marks entered by the user.  
It also tells whether the student has **passed** or **failed**.

## 📌 How it works
1. The program asks the user to enter marks.
2. It checks the marks against conditions and assigns a grade:
   - Marks > 90 → A grade (Pass)
   - Marks > 80 → B grade (Pass)
   - Marks ≥ 33 → C grade (Pass)
   - Marks < 33 → D grade (Fail)

## 🖥️ Code
```python
a = int(input("Enter the marks of user A = "))

if a > 90:
    print("Person is in A grade")
    print("Person is pass")

elif a > 80:
    print("Person is in B grade")
    print("Person is pass")

elif a >= 33:
    print("Person is in C grade")
    print("Person is pass")

else:
    print("Person is in D grade")
    print("Person is fail")
```

## ✅ Example Runs

**Input:** `95`  
```
Person is in A grade
Person is pass
```

**Input:** `60`  
```
Person is in C grade
Person is pass
```

**Input:** `20`  
```
Person is in D grade
Person is fail
```

---

Made with ❤️ in Python 🐍
