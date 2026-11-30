# 📝 Worksheet: 02 - Scalar Types and Control Flow

Use this worksheet to reinforce your understanding of variables, arithmetic, comparisons, and decision logic. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Scalar Types and Casting

1. What is the output of the following code?

```python
x = 10
print(type(x))
```

   `Answer:` `<class 'int'>`

2. What scalar type would best represent:
   - A person's name: _______
   - Their age: _______
   - Whether they passed a test: _______

**Answer:** `A person's name: 'str. Their age: 'int'. Whether they passed a test: 'bool'`

3. Why does `int('21')` work, but `int('twenty-one')` raise an error?  
   `Answer:` `int('21') works because the string contains a valid number. int('twenty-one') raise an error because Python cannot convert those letters into an integer.`

---

### ✏️ Task: Type Practice

```python
# Create a variable for each type and print its value and type.
# Example: an int, float, str, and bool.

age = 21
price = 19.99
name = "Andrea"
passed = True

print(age, type(age))
print(price, type(price))
print(name, type(name))
print(passed, type(passed))
```


### ✏️ Task: Arithmetic

```python
# Given: hours_worked = 37, hourly_rate = 15.50
# Print the total pay.
# Print the total pay rounded to 2 decimal places (hint: round()).

hours_worked = 37
hourly_rate = 15.50

total_pay = hours_worked * hourly_rate

print(total_pay)
print(round(total_pay, 2))
```

### ✏️ Task: Casting Round Trip

```python
# Given: user_input = "3.14159"
# Convert it to a float, then print it rounded to 2 decimal places.

user_input = "3.14159"

number = float(user_input)

print(round(number, 2))
```

### 🤖 Explain It

In your own words: why does `input()` always return a string, and why does that matter when you want to do math with what the user typed?

**Answer:** `The input() function treats ecerything the user types as text.  If we want to do math with the input, we need to convert it into an integer or float first.`
---

## 🔁 Section 2: Comparison Operators

4. What does the `!=` operator mean?

   `Answer:` `The != operator means not equal to. It checks if two values are different.`

5. What will the following code print?

```python
a = 5
b = 3
print(a < b or b < 10)
```

   `Answer:` `True`

6. What does `0 <= score <= 100` check, and how would you write the same thing *without* chaining?  
   `Answer:` `It checks if the score is between 0 and 100, including 0 and 100`
   `score >= 0 and score <= 100`

---

### ✏️ Task: Comparison Practice

```python
# Given: temperature = 98.6
# Print True if it's within normal human body temperature range (97.0 to 99.0), else False.
# Try it both as a chained comparison and as two separate comparisons joined with "and".
 
temperature = 98.6

print(97.0 <= temperature <= 99.0)

print(temperature >= 97.0 and temperature <= 99.0)
```

### 🤖 Explain It

In your own words: what's the difference between `=` and `==` in Python? Why does mixing them up cause errors (or worse, silently wrong code)?

**If you've written C++:** explain why `0 <= score <= 100` is safe to write in Python but dangerous to write in C++. What does the C++ version actually evaluate to, and how would you fix it?

**Answer:** `The = operator assigns a value to a variable, while == checks if two values are equal. Mixing them up can cause errors because assigning and comparing are two different operations.`
`C++ question: Python checks both comparisons, while C++ evaluates the first comparison as either 1 or 0 and then compares that result to 100. This can give an incorrect result.`
`Correct way: 0 <= score && score <= 100`

---

## 🔀 Section 3: Control Flow

7. Write a conditional that prints "Pass" if a grade is >= 70, and "Fail" otherwise.

```python
# Your code:
grade = 85

if grade >= 70:
   print("Pass")
else:
   print("Fail")
```

8. What does `elif` allow you to do that separate `if` statements don't?  
   `Answer:` `elif allows us to check another condition only if the previous conditions were false. Separate if statements check each condition independently.`

9. What will this print?

```python
age = 16
has_ticket = False
print(age >= 13 and has_ticket)
```

   `Answer:` `False`

---

### ✏️ Task: Multi-Branch Logic

```python
# Given: bmi = 22.5
# Print the BMI category:
# "Underweight" (< 18.5), "Normal" (18.5-24.9), "Overweight" (25-29.9), "Obese" (30+)

bmi = 22.5

if bmi < 18.5:
   print("Underweight")
elif bmi < 25:
   print("Normal")
elif bmi < 30:
   print("Overweight")
else:
   print("Obese")
```

### ✏️ Task: Multi-Line Branches

```python
# Given: cart_items = 3, member_since_days = 400
# In the if-branch (member_since_days >= 365): compute a "loyalty discount" of 15%,
#   print the discount amount, and print the final price.
# In the else-branch: print that there's no discount yet, and print the full price.
# Use item_price = 20.00 per item as the starting subtotal.
# Each branch should have at least 3 lines — this is the same shape as the
# "One Branch, Many Lines" example in the notebook.

cart_items = 3
member_since_days = 400
item_price = 20.00

subtotal = cart_items * item_price

if member_since_days >= 365:
   discount = subtotal * 0.15
   print(f"Discount: ${discount:.2f}")
   print(f"Final price: ${subtotal - discount:.2f}")
else:
   discount = 0
   print("No discount yet")
   print(f"Full price: ${subtotal:.2f}")
```

### ✏️ Task: Your Turn

Write a program that asks for the weather and prints:
- "Bring sunscreen" if it's sunny
- "Take an umbrella" if it's raining
- "Check the forecast" otherwise

```python
weather = input("What is the weather like? ")

if weather == "sunny":
   print("Bring sunscreen")
elif weather == "raining":
   print("Take an umbrella")
else:
   print("Check the forecast")
```

### 🤖 Explain It

In your own words: what's the difference between using `and` versus writing nested `if` statements to check two conditions? Do they always produce the same result?

**Answer:** `Using and allows us to check two conditions in one statement. Nested if statements check one condition first and then check the second condition inside it. They can produce the same result, but nested if statements allows us to perform different actions for each condition.`

---

## 🚀 Section 4: Going Further (Optional)

These pair with the "🔥 Challenge" sections in the notebooks — skip if you haven't gotten there yet.

### ✏️ Task: Conditional Expression

```python
# Rewrite this as a one-line conditional expression:
# if temperature > 90:
#     comfort = "too hot"
# else:
#     comfort = "fine"
```

### ✏️ Task: Float Precision

```python
# Predict, then check: does 0.1 + 0.1 + 0.1 == 0.3 evaluate to True or False in Python?
# Write a "close enough" check instead of using == directly.
```

### ✏️ Task: Match Statement

```python
# Given: grade_letter = 'B'
# Use match/case to print:
#   "Excellent" for 'A'
#   "Good" for 'B' or 'C'
#   "Needs improvement" for anything else (use the "_" wildcard case)
```

### 🤖 Explain It

**If you've written C++:** how is Python's `match`/`case` similar to a C++ `switch`? What can `match` do (strings, multiple values per case with `|`) that a plain C++ `switch` can't?

---

## 🧾 Submit Checklist

- [ ] I practiced creating and casting each scalar type.
- [ ] I used arithmetic operators, including `//` and `%`.
- [ ] I wrote conditionals using comparison and logical operators.
- [ ] I used a chained comparison at least once.
- [ ] I wrote at least one branch with multiple lines inside it.
- [ ] I completed the "Explain It" prompts in my own words.
