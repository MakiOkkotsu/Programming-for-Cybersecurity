<p align="center">
  <img src="images/banner.svg" alt="Introduction to Python" width="100%">
</p>

My notes and practical work from the *Introduction to Python* module on HTB Academy.

> **Note:** This repo documents my own work, in my own words. It doesn't contain course material, flags or answers.

**Status:** Completed. I passed the end-of-module test.

| Type | Difficulty | Estimated time | Tier |
|---|---|---|---|
| General | Medium | 3h | I |

## What this module is about

I'm learning the basics of Python so I can write my own security scripts.

## What I aim to learn

By the end of this module, I aim to be able to:

- use variables, data types, loops and functions
- read and write files
- handle errors in my scripts

## Module summary

I started with setting up a Python environment and worked through to object-oriented programming. Along the way I covered conditions and loops, functions, modules and packages, file handling, error handling, debugging, data structures, sorting and classes.

## Task 1

In this task I practised how loops behave and ran Python scripts on a Linux machine.

1. I looked at how to control a loop, including how to stop it early and leave it completely.
2. I connected to the Linux lab machine over SSH.
3. I ran two provided Python scripts from the terminal with `sudo python3`, then checked what each one printed.
4. I wrote Python code to add up a range of whole numbers, using a program to do the repetitive work instead of doing it by hand.

## Working with lists

I read through a provided Python script with `cat` before running it. The script built a new list of squared numbers, and I had to work out how to pick out one particular item from it. I then ran the script to see its output.

## Notes

### Running a script

```bash
python3 script.py
```

I only add `sudo` when the script, or the folder it's in, needs higher permissions.

### Variables and data types

A variable is a name for a value. Python works out the type by itself.

```python
username = "analyst"      # string (text)
failed_logins = 3         # integer (whole number)
risk_score = 7.5          # float (decimal number)
is_admin = True           # boolean (yes or no)
```

### Operators

| Operators | Used for |
|---|---|
| `+` `-` `*` `/` | Maths |
| `==` `!=` `<` `>` | Comparing values |
| `and` `or` `not` | Combining conditions |

### Conditions

Indentation matters in Python: it shows which lines belong to the condition.

```python
if failed_logins > 10:
    print("Investigate")
elif failed_logins > 0:
    print("Keep watching")
else:
    print("All clear")
```

### Loops

A `for` loop goes through a sequence of items. A `while` loop repeats as long as a condition is true.

```python
for ip in ["192.0.2.10", "192.0.2.20"]:
    print("Checking", ip)

attempts = 0
while attempts < 3:
    attempts += 1
```

`range(start, stop)` produces whole numbers from `start` up to, but not including, `stop`.

### Keeping a running total

```python
total = 0
for count in [4, 8, 15]:
    total += count
print(total)
```

### Functions

A function is a block of code I can reuse.

```python
def is_suspicious(failed_logins):
    return failed_logins > 10
```

### Modules

A module is a `.py` file that groups related code so I can reuse it. If I save this as `log_tools.py`:

```python
def is_suspicious(failed_logins):
    return failed_logins > 10
```

I can use it from another script in the same folder with `import`:

```python
import log_tools

print(log_tools.is_suspicious(12))
```

### Packages

A package is a folder that groups related modules. The folder name has no `.py` extension, only the files inside it do. I usually add an `__init__.py` file to mark it as a package.

```text
my_tools/
    __init__.py
    log_tools.py
main.py
```

In `main.py`, I can import a module from the package and call its functions:

```python
from my_tools import log_tools

log_tools.is_suspicious(12)
```

I can share a package by putting it on a platform such as GitHub for others to download.

### Lists and indexing

A list stores several values in order. Python counts positions from 0, not 1.

```python
ports = [22, 80, 443]

print(ports[0])    # first item
print(ports[1])    # second item
print(len(ports))  # number of items
```

### Squaring numbers and list comprehensions

`**` raises a number to a power, so `n**2` squares it. A list comprehension builds a new list from an existing one in a single line:

```python
sizes = [3, 5, 10]
squares = [n**2 for n in sizes]
print(squares)    # [9, 25, 100]
```

### Data structures

A data structure is a way of organising values. This is how I tell them apart, with a security example for each:

| Structure | Ordered and indexed? | Can I change it? | When I'd use it |
|---|---|---|---|
| List | Yes | Yes | Log lines in the order they arrived |
| Tuple | Yes | No | A fixed pair, such as an IP address and port |
| Set | No | Yes | Unique IP addresses, with duplicates removed |
| Dictionary | Keeps insertion order, looked up by key | Yes | Failed login count for each username |
| Array | Yes | Yes | Many numbers of the same type |
| Graph | No | Depends on how I build it | Which machines connect to each other |
| Tree | Arranged as parent and child | Depends on how I build it | Folders, or processes and the ones they start |

```python
events = ["login", "logout", "login"]      # list
endpoint = ("192.0.2.10", 22)              # tuple
unique_events = set(events)                # set
failed = {"alice": 2, "bob": 7}            # dictionary

from array import array
ports = array("i", [22, 80, 443])          # array of integers

network = {"laptop": ["server"], "server": ["laptop", "database"]}  # graph
folders = {"home": {"alice": {}, "bob": {}}}                        # tree
```

Python has no built-in graph or tree type, so here I build them from dictionaries and lists.

### Reading and writing files

`with` closes the file for me, even if something goes wrong.

```python
with open("notes.txt", "w") as file:
    file.write("failed login: bob\n")

with open("notes.txt") as file:
    for line in file:
        print(line.strip())
```

### Error handling

`try` and `except` let my script deal with a problem instead of crashing.

```python
try:
    with open("missing.log") as file:
        print(file.read())
except FileNotFoundError:
    print("I couldn't find that log file")
```

### Debugging with pdb

Adding `breakpoint()` pauses the script and opens the `pdb` debugger. There I use `n` to run the next line, `p name` to print a value, `c` to continue and `q` to quit.

### Comprehensions and generators

```python
users = ["alice", "bob"]
lengths = {name: len(name) for name in users}    # dictionary comprehension
upper = (name.upper() for name in users)         # generator: makes values as needed
```

### Sorting

Python has `sorted()` built in. The module also covered how bubble sort (swapping neighbouring items) and quicksort (splitting around a chosen value) work.

```python
print(sorted([8, 3, 10, 1]))                  # [1, 3, 8, 10]
```

### Object-oriented programming

A class is a blueprint for objects that hold data and behaviour.

```python
class Detector:
    def __init__(self, limit):
        self._limit = limit              # encapsulation: meant for internal use

    def check(self, count):
        return count > self._limit

    def describe(self):
        return "generic detector"

class LoginDetector(Detector):           # inheritance
    def describe(self):                  # polymorphism: same method, new behaviour
        return "failed login detector"
```

## What I learned

- Loops save me from repeating the same work by hand.
- I can control when a loop stops, not just when it starts.
- `range()` leaves out its end value, so I need to check where my loop finishes.
- I can run Python scripts on a remote Linux machine from the terminal.
- Modules and packages keep my code organised, so I can reuse it instead of copying it.
- Positions in a list start at 0, so I need to count carefully.
- Reading a script before I run it helps me understand what it will do.
- Choosing the right data structure makes my code simpler, for example using a set to remove duplicates.
- Error handling stops one missing file or bad input from crashing my whole script.
- Debugging line by line shows me what my variables actually hold.
- Classes let me build tools that I can extend without rewriting them.
