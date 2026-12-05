# 📝 Quiz: 05 - Foundations

45 questions covering all 8 Foundations notebooks, in order: magic commands, Jupyter workflow, getting help, Markdown, files and paths, data I/O, plotting with NumPy, and timing. Mix of multiple choice, true/false, code-tracing, and short answer.

This is a conceptual self-check. For hands-on practice writing and running real code, see `Foundations_Quiz.ipynb` in this folder.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Magic Commands (01)

**1.** (Multiple Choice) Which magic command shows your current working directory?
A) `%pwd`  B) `%cd`  C) `%ls`  D) `%dir`

**Answer:** `A) %pwd`

**2.** (Short Answer) What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?

**Answer:** `A line magic (%) operates on a single line, a cell magic (%%) operates on an entire cell, and a shell command (!) executes an operating system command.`

**3.** (Code Tracing) A folder contains only `a.csv` and `b.txt`. What kind of value is stored in `files`, and what does it contain?
```python
files = !ls
```

**Answer:** `It stores a list-like object containing the filenames ['a.csv', 'b.txt']`

**4.** (True/False) `%cd ..  # go up one folder` moves you to the parent folder.

**Answer:** `False`

**5.** (Short Answer) Inside a notebook, why should you install packages with `%pip install` instead of `!pip install`?

**Answer:** `%pip install installs packages into the Python environment used by the current notebook kernel, while !pip install may use a different environment.`

**6.** (True/False) `%who` only shows variable *names*, while `%whos` also shows their types and a value summary.

**Answer:** `True`

---

## Section B — Jupyter Workflow (02)

**7.** (Multiple Choice) In Command mode, which keyboard shortcut inserts a new cell *below* the current one?
A) `A`  B) `B`  C) `D D`  D) `M`

**Answer:** `B) `B``

**8.** (Short Answer) What's the practical difference between Command mode and Edit mode? You press `B` and the letter "b" appears in your code. What happened, and what should you press?

**Answer:** `Command mode is used to manage entire cells, while Edit mode is used to type inside cells. If the letter "b" appears, I am in Edit mode and need to press Esc before pressing B.`

**9.** (Code Tracing) What does this cell display when it runs?
```python
x = 5
x * 2
x * 3
```

**Answer:** `15`

**10.** (Short Answer) A cell near the bottom of a notebook shows `[7]`, and the cell above it shows `[9]`. What does that tell you?

**Answer:** `The cell at the bottom was executed before the cell above it. Execution counts show the order of execution, not the position of the cells.`

**11.** (True/False) If you delete the cell that created the variable `message`, `message` is removed from memory immediately.

**Answer:** `False`

**12.** (Short Answer) Why should you **Restart & Run All** before submitting a notebook?

**Answer:** `Restart & Run All ensures that the notebook runs correctly from top to bottom without relying on previously stored variables or hidden kernel state.`

---

## Section C — Getting Help (03)

**13.** (Short Answer) `?` shows a docstring. What does `??` sometimes show that `?` doesn't, and why doesn't it always work?

**Answer:** `?? can display the source code of a function in addition to its documentation. It does not always work because some functions are implemented in compiled languages or their source code is unavailable.`

**14.** (Multiple Choice) The signature is `sorted(iterable, /, *, key=None, reverse=False)`. Which call is valid?
A) `sorted(iterable=nums)`  B) `sorted(nums, None, True)`  C) `sorted(nums, reverse=True)`  D) `sorted()`

**Answer:** `C) sorted(nums, reverse=True)`

**15.** (Code Tracing) What error does this raise, and what does it mean?
```python
numbers = [1, 2, 3]
numbers.mean()
```

**Answer:** `AttributeError — Python lists do not have a .mean() method.`

**16.** (Short Answer) A long traceback fills the screen. Which line should you read first, and why?

**Answer:** `Read the last line first because it identifies the error type and explains what went wrong.`

**17.** (Short Answer) What does `dir(obj)` give you that Tab completion doesn't?

**Answer:** `dir(obj) returns an actual list of the object's attributes and methods, including internal names, which can be searched or filtered using Python.`

---

## Section D — Markdown (04)

**18.** (Short Answer) What's the Markdown syntax for a level-2 heading (like `## Section 2`)?

**Answer:** `## Section 2`

**19.** (Short Answer) How do you write **inline** LaTeX math in a Markdown cell, versus a **block** equation on its own line(s)?

**Answer:** `Inline math uses single dollar signs, while block math uses double dollar signs.

Inline: $x^2$

Block:
$$
x^2
$$`

**20.** (Short Answer) The Markdown text `The item costs $5 and the tax is $2.` renders strangely. Why, and how do you fix it?

**Answer:** `Markdown interprets dollar signs as LaTeX math delimiters. Escape them using a backslash.

The item costs \$5 and the tax is \$2.`

**21.** (Short Answer) You typed two lines directly under each other in a Markdown cell, but they render as **one** line. Name two ways to fix it.

**Answer:** `Add two spaces at the end of the first line or use the HTML line break tag <br>`

**22.** (Short Answer) Why might you add narrative Markdown cells between code cells instead of just writing code comments?

**Answer:** `Markdown cells allow me to explain my code, results, and conclusions using formatted text. This makes notebooks more organized and easier to understand than using only code comments.`

---

## Section E — Files and Paths (05)

**23.** (Code Tracing) What does this print?
```python
with open('x.txt', 'w', encoding='utf-8') as f:
    f.write('hi')

with open('x.txt', 'r', encoding='utf-8') as f:
    print(f.read())
```

**Answer:** `hi`

**24.** (Multiple Choice) Which file mode adds to the end of an existing file **without** erasing it?
A) `'r'`  B) `'w'`  C) `'a'`  D) `'x'`

**Answer:** `C) `'a'``

**25.** (Code Tracing) What does this print?
```python
from pathlib import Path
p = Path('data') / 'sales_2026.csv'
print(p.name, p.stem, p.suffix)
```

**Answer:** `sales_2026.csv sales_2026 .csv`

**26.** (Short Answer) Why is it good practice to use a relative path (like `'data/file.csv'`) instead of an absolute path (like `'C:/Users/yourname/...'`) in a notebook you'll share or submit?

**Answer:** `Relative paths make notebooks portable because they do not depend on a specific user's computer or directory structure.`

**27.** (Code Tracing) `scores.csv` contains the two lines `Name,Score` and `Alice,90`. What does this print, and why might that cause a problem?
```python
import csv
with open('scores.csv', newline='', encoding='utf-8') as f:
    rows = list(csv.reader(f))
print(rows[1])
```

**Answer:** `['Alice', '90']
The score is returned as a string instead of an integer, so it must be converted before performing mathematical calculations.`

**28.** (True/False) After saving `{'point': (3, 4)}` with `json.dump` and reading it back with `json.load`, you get back exactly the same dictionary.

**Answer:** `False. JSON converts tuples into lists, so the dictionary becomes {'point': [3, 4]}.`

---

## Section F — Data Input and Output (06)

**29.** (Short Answer) What does `pd.read_csv('file.csv')` return?

**Answer:** `It returns a Pandas DataFrame containing the data from the CSV file.`

**30.** (Multiple Choice) Which DataFrame method shows summary statistics (mean, standard deviation, min/max, etc.)?
A) `.head()`  B) `.info()`  C) `.describe()`  D) `.columns()`

**Answer:** `C) .describe()`

**31.** (Short Answer) You save a DataFrame with `df.to_csv('out.csv')`, read it back, and find an extra `Unnamed: 0` column. What caused it, and how do you prevent it?

**Answer:** `Pandas saves the DataFrame's index by default, which creates an extra column when the file is read back. Prevent it by using:
df.to_csv('out.csv', index=False)`

**32.** (Short Answer) What does JSON written with `orient='records'` look like, and why is it usually the layout you want?

**Answer:** `It creates a list of JSON objects, with each object representing one row. This format is easy to read and commonly used when sharing data or working with APIs.

[
  {"Name": "Alice", "Score": 90},
  {"Name": "Bob", "Score": 85}
]`

**33.** (Short Answer) After `pd.read_csv`, the ZIP code `02108` shows up as `2108`. Why, and how do you fix it?

**Answer:** `Pandas interprets the ZIP code as an integer and removes the leading zero. Specify the column's data type as a string:
pd.read_csv('file.csv', dtype={'Zip': str})`

**34.** (Short Answer) What does `pd.read_excel('file.xlsx', sheet_name=None)` return?

**Answer:** `It returns a dictionary where the keys are the Excel sheet names and the values are DataFrames containing each sheet's data.`

---

## Section G — Plotting with NumPy and Matplotlib (07)

**35.** (Code Tracing) What do these two lines print?
```python
print([1, 2] * 2)
print(np.array([1, 2]) * 2)
```

**Answer:** `
[1, 2, 1, 2]
[2 4]

Python repeats the list, while NumPy multiplies each element`

**36.** (Matching) Choose the best chart (line, bar, scatter, or histogram) for each question:
a) Which department sold the most?

**Answer:** `Bar chart`

b) How did daily website visits change over a month?

**Answer:** `Line plot`

c) Is there a relationship between price and units sold?

**Answer:** `Scatter plot`

d) What is the distribution of customer order values?

**Answer:** `Histogram`


**37.** (Short Answer) A histogram and a bar chart both draw rectangles. What's the difference in what they show?

**Answer:** `A histogram shows the frequency distribution of numerical data grouped into intervals, while a bar chart compares values across separate categories.`

**38.** (Short Answer) You call `plt.show()` and then `plt.savefig('chart.png')`, and the saved image is blank. Why?

**Answer:** `plt.show() can close or clear the current figure, causing the saved image to be blank. Call plt.savefig() before plt.show().`

**39.** (Short Answer) On a box plot, what does the line **inside** the box represent, and what do the dots **beyond** the whiskers represent?

**Answer:** `The line inside the box represents the median. The dots beyond the whiskers represent potential outliers.`

---

## Section H — Timing and Performance (08)

**40.** (Short Answer) What's the difference between `%time` and `%timeit`, and why is `%timeit` more trustworthy for comparisons?

**Answer:** `%time measures the execution time of a statement once, while %timeit runs it multiple times. %timeit is more reliable because repeated measurements reduce the effect of temporary performance fluctuations.`

**41.** (Short Answer) Why is a NumPy vectorized operation like `arr ** 2` usually much faster than a Python `for` loop doing the same calculation element by element?

**Answer:** `NumPy uses optimized compiled code to perform operations on entire arrays, avoiding the overhead of executing a Python loop for each element.`

**42.** (True/False) A variable created inside a `%%timeit` cell is available in the cells after it.

**Answer:** `False`

**43.** (Short Answer) What's unfair about comparing `%timeit np.array(my_list) ** 2` against `%timeit arr ** 2` to decide whether squaring is fast?

**Answer:** `The first statement measures both array creation and squaring, while the second only measures squaring. Both arrays should be created before timing to make the comparison fair.`

**44.** (Short Answer) Why is `[s / max(scores) for s in scores]` slow for large lists? How would you fix it, and roughly what happens to its runtime when the list doubles in size?

**Answer:** `It is slow because max(scores) is recalculated for every element. Calculate the maximum once before the list comprehension.

max_score = max(scores)
normalized = [s / max_score for s in scores]

The original code has O(n²) time complexity, so doubling the list size roughly quadruples its runtime. The improved version has O(n) complexity, so doubling the list size roughly doubles its runtime.`

**45.** (Multiple Choice) What does `%prun` show you?
A) Only the total time of the cell  B) How much time was spent in each function called  C) How much memory each variable uses  D) The source code of a function

**Answer:** `B) How much time was spent in each function called.`