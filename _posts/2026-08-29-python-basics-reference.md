---
title: Python basics, in one page
date: 2026-08-29
tags: [python, reference]
excerpt: Strings, lists, dictionaries, control flow, exceptions, functions, files, imports, logging and the full operator table — the working subset of Python on a single scrollable page, with the aliasing and mutability traps that catch people flagged as they come up.
draft: false
---

A reference page for the parts of Python that come up daily: the built-in
containers and what they cost you, control flow, exception handling, file and
module basics, logging configured properly, and the complete operator table.
It is meant to be scrolled and copied from.

```{note} Where this comes from
Adapted from [Eya Garci's guide to basic operations in Python](https://eyagarci.github.io/posts/Python/),
published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The
selection of topics is hers; the prose is rewritten, the outputs are corrected
against a real interpreter, and the notes on aliasing, mutable defaults and
logger configuration are additions.
```

## Strings

A string is an immutable sequence of Unicode code points. Every operation
below returns a new string rather than modifying one.

### Joining

```python
first_name = "Eya"
last_name = "Garci"
full_name = first_name + " " + last_name
print(full_name)          # Eya Garci
```

`+` is fine for two or three pieces. For many, `"".join(parts)` is both faster
and clearer, because `+` in a loop builds a new string every iteration.

### Formatting

```python
city = "Paris"
population = 2_200_000
area = 105.4

print(f"{city} has {population:,} inhabitants over {area} km².")
# Paris has 2,200,000 inhabitants over 105.4 km².
```

The underscores in `2_200_000` are a source-level readability feature — the
value is the integer 2200000. The `:,` in the f-string is what puts the
separators back on output.

### Methods

```python
s = "Hello, World!"

s.lower()          # 'hello, world!'
s.upper()          # 'HELLO, WORLD!'
s.split(", ")      # ['Hello', 'World!']
s.strip()          # whitespace off both ends
s.replace("World", "there")   # 'Hello, there!'
```

None of these change `s`. `s.lower()` on its own line does nothing at all —
you have to assign the result.

### Slicing

```python
s = "Hello, World!"

s[7:]      # 'World!'
s[:5]      # 'Hello'
s[-6:]     # 'World!'
s[::-1]    # '!dlroW ,olleH'
```

## Lists

Ordered, mutable, and happy to hold mixed types.

```python
my_list = [1, 2, 3, 4, 5]
my_list[0]        # 1
my_list[-1]       # 5
```

### Adding and removing

```python
my_list.append(6)          # [1, 2, 3, 4, 5, 6]
my_list.remove(3)          # [1, 2, 4, 5, 6]  — removes the first value 3
popped = my_list.pop()     # 6, and the list loses its last element
```

`remove` takes a *value* and raises `ValueError` if it is not there; `pop`
takes an *index* and defaults to the last.

### Copying

```{warning} Assignment does not copy
`list2 = list1` binds a second name to the same list. Mutating through either
name is visible through both.
```

```python
list1 = [1, 2, 3]
list2 = list1
list2.append(4)
print(list1)      # [1, 2, 3, 4]  — surprising, if you expected a copy
```

For an independent copy:

```python
list2 = list1.copy()      # or list1[:], or list(list1)
list2.append(4)
print(list1)      # [1, 2, 3]
```

All three are *shallow*: the new list is separate, but the objects inside are
still shared. If the elements are themselves lists or dicts, use
`copy.deepcopy`.

## Dictionaries

Key-value pairs. Since Python 3.7 they preserve insertion order.

```python
person = {"name": "Arti", "age": 29, "city": "New York"}

person["name"]              # 'Arti'
person.get("email")         # None — no exception
person.get("email", "n/a")  # 'n/a'
```

`person["email"]` on a missing key raises `KeyError`. Use `[]` when absence is
a bug and `.get()` when it is expected.

### Adding and removing

```python
person["email"] = "arti@example.com"
del person["age"]
person.pop("city", None)     # removes and returns; None if absent
```

### Iterating

```python
for key, value in person.items():
    print(key, value)

for key in person:           # keys, by default
    ...

for value in person.values():
    ...
```

## Control flow

```python
x = 10

if x > 7:
    print("greater than 7")
elif x == 7:
    print("exactly 7")
else:
    print("less than 7")
```

```python
for i in range(5):           # 0, 1, 2, 3, 4
    print(i)

count = 0
while count < 5:
    print(count)
    count += 1
```

`range(5)` stops *before* 5. `range(2, 10, 3)` gives 2, 5, 8 — start, stop,
step.

## Exceptions

```python
try:
    x = 1 / 0
except ZeroDivisionError:
    print("cannot divide by zero")
```

Several kinds at once:

```python
try:
    x = 1 / 0
except (ZeroDivisionError, ValueError):
    print("arithmetic or value problem")
```

Keeping the message:

```python
try:
    x = 1 / 0
except Exception as e:
    print(f"failed: {e}")
```

```{tip} Catch narrowly
A bare `except Exception` around a large block hides typos and swallows
`KeyboardInterrupt`'s siblings. Catch the specific error you know how to
handle, as close as possible to the call that raises it, and let everything
else propagate.
```

## Functions

```python
def greet(name):
    return f"Hello, {name}"


def greet(name="World"):              # default argument
    return f"Hello, {name}"


def sum_all(*args):                   # any number of positional arguments
    return sum(args)


def configure(**kwargs):              # any number of keyword arguments
    return kwargs
```

```{warning} Never default to a mutable
`def f(items=[])` creates the list **once**, at definition time, and every call
that relies on the default shares it — so it fills up across calls. Write
`def f(items=None)` and `items = [] if items is None else items` inside.
```

## Files

```python
with open("file.txt", "r", encoding="utf-8") as f:
    content = f.read()

with open("file.txt", "w", encoding="utf-8") as f:
    f.write("Hello, World!")

with open("file.txt", "a", encoding="utf-8") as f:
    f.write("\nappended")
```

`with` closes the file even if the body raises. Always pass `encoding` —
without it Python uses a platform-dependent default, which is how a file
written on Windows becomes unreadable in CI.

## Imports

```python
import math                    # math.sqrt(2)
from math import sqrt          # sqrt(2)
import numpy as np             # the conventional alias
```

Dates:

```python
from datetime import datetime, timedelta

now = datetime.now()
now.strftime("%Y-%m-%d %H:%M:%S")
tomorrow = now + timedelta(days=1)
```

## Logging

The quick version:

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.info("started")
```

The levels, in order of severity:

```python
logging.debug("developer detail")
logging.info("normal progress")
logging.warning("something unexpected but survivable")
logging.error("an operation failed")
logging.critical("the program cannot continue")
```

`basicConfig` sets the root logger, and only the first call has any effect.
To a file:

```python
logging.basicConfig(filename="app.log", level=logging.INFO)
```

### A named logger with two destinations

In anything larger than a script, take a named logger and attach handlers —
console at debug level, file at info, both with the same format:

```python
import logging

logger = logging.getLogger("my_logger")
logger.setLevel(logging.DEBUG)

console_handler = logging.StreamHandler()
console_handler.setLevel(logging.DEBUG)

file_handler = logging.FileHandler("app.log")
file_handler.setLevel(logging.INFO)

formatter = logging.Formatter("%(asctime)s - %(name)s - %(levelname)s - %(message)s")
console_handler.setFormatter(formatter)
file_handler.setFormatter(formatter)

logger.addHandler(console_handler)
logger.addHandler(file_handler)

logger.debug("console only")
logger.info("console and file")
```

The logger's own level is the first gate and each handler's level is the
second, so a message must clear both. A logger left at the default `WARNING`
will drop your `info` calls before any handler sees them — the usual reason
"logging does not work".

### Exceptions in the log

```python
try:
    x = 1 / 0
except Exception as e:
    logging.error(f"failed: {e}", exc_info=True)
```

`exc_info=True` attaches the traceback. Without it you learn that something
broke but not where; `logging.exception(...)` inside an `except` block is the
shorthand for the same thing.

## Operators

### Arithmetic

```python
3 + 2     # 5
3 - 2     # 1
3 * 2     # 6
3 / 2     # 1.5   — true division, always a float
3 % 2     # 1     — remainder
3 ** 2    # 9     — power
3 // 2    # 1     — floor division
```

`//` floors towards negative infinity, so `-3 // 2` is `-2`, not `-1`.

### Comparison

```python
3 == 2    # False
3 != 2    # True
3 > 2     # True
3 < 2     # False
3 >= 2    # True
3 <= 2    # False
```

Comparisons chain: `0 <= x < 10` means what it looks like.

### Logical

```python
True and False    # False
True or False     # True
not True          # False
```

Both are short-circuiting and return one of the operands, not a bool — `a or
b` evaluates to `b` when `a` is falsy, which is why `x = value or default`
works.

### Assignment

```python
a = 3
a += 2    # 5
a -= 1    # 4
a *= 2    # 8
a /= 4    # 2.0  — note the float, /= is true division
```

### Bitwise

```python
3 & 2     # 2   0b11 & 0b10 = 0b10
3 | 2     # 3   0b11 | 0b10 = 0b11
3 ^ 2     # 1   0b11 ^ 0b10 = 0b01
~3        # -4  two's complement
3 << 1    # 6   shift left  = ×2
3 >> 1    # 1   shift right = ÷2, floored
```

Python integers are arbitrary precision, so `1 << 100` is a perfectly ordinary
number and shifts never overflow.

### Membership and identity

```python
numbers = [1, 2, 3, 4, 5]
3 in numbers          # True
6 not in numbers      # True
```

```python
a = [1, 2, 3]
b = a
c = [1, 2, 3]

a is b        # True  — the same object
a is c        # False — equal, but two objects
a == c        # True
a is not c    # True
```

`==` compares values, `is` compares identity. Use `is` only for `None`,
`True` and `False`.

## Putting it together

A script that uses most of the above at once:

```python
import logging

logging.basicConfig(level=logging.INFO)


def greet(name: str) -> str:
    return f"Hello, {name}!"


def is_even(number: int) -> bool:
    return number % 2 == 0


def add(a, b):
    return a + b


logging.info("starting")

name = "Ivan"
age = 30
numbers = [1, 2, 3, 4]
person = {"name": "Ivan", "age": 30}

if age >= 18:
    logging.info("adult")
elif age >= 13:
    logging.info("teenager")
else:
    logging.info("child")

logging.info(greet(name))

try:
    result = add("10", 20)          # str + int is a TypeError
except TypeError as e:
    logging.error(f"failed: {e}", exc_info=True)

counter = 0
while counter < 3:
    logging.info(f"counter at {counter}")
    counter += 1

logging.info("even" if is_even(10) else "odd")
logging.info("done")
```

The `add("10", 20)` call is deliberate: `+` is defined for two strings and for
two numbers, but not across the two, so it raises `TypeError` rather than
guessing what you meant. That refusal to coerce is the reason type errors in
Python surface at the point of the mistake instead of three functions later.
