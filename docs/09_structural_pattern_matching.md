# 09. Structural Pattern Matching: Does Python Have a `switch`?

This document explores why Python traditionally lacked a C-style `switch` statement and how **Structural Pattern Matching** (`match` / `case`, introduced in Python 3.10 via PEP 634) solves far more complex data-destructuring problems.

---

## 🚦 1. Why Python Had No Traditional `switch`
* Historically, Python avoided a simple value-matching `switch` (see PEP 3103) because `if / elif / else` chains and dictionary dispatch tables (`dict.get(key, default)`) already handled scalar value branching cleanly.
* Simple `switch` statements only compare **equality** against primitive constants and often suffer from accidental fall-through bugs.

---

## 🧩 2. `match` / `case`: Structural Pattern Matching
Instead of a basic value switch, Python introduced **Structural Pattern Matching**, which inspects the **shape, type, and nested structure** of an object while simultaneously unpacking its values.

### Core Syntax & Wildcard (`_`)
* `match subject:` evaluates the target expression once.
* `case pattern:` tests structural compatibility from top to bottom and executes **only the first matching branch** (no `break` needed; no fall-through).
* `case _:` acts as the default wildcard catch-all pattern (never binds a variable).

---

## 🔍 3. Key Pattern Types

### A. Literal & OR Patterns (`|`)
```python
match status_code:
    case 200 | 201:
        action = "Success"
    case 404:
        action = "Not Found"
    case _:
        action = "Unhandled Status"
```

### B. Sequence Unpacking Patterns
Matches lists or tuples by length and structure, supporting star unpacking (`*rest`):
```python
match command.split():
    case ["deploy", service]:
        print(f"Deploying {service}")
    case ["scale", service, *nodes]:
        print(f"Scaling {service} across {nodes}")
```

### C. Mapping (Dictionary) Patterns
Matches partial keys cleanly (extra keys in the dictionary are ignored by default):
```python
match event:
    case {"type": "server_down", "host": host}:
        alert(host)
```

### D. Class Patterns & Guards (`if`)
Matches object attributes by class type and applies conditional **guards** (`if` clauses):
```python
match server:
    case Server(os="ubuntu", services=svcs) if len(svcs) > 0:
        print(f"Active Ubuntu node with {len(svcs)} services")
```

---

## Does Python have a `switch` statement?

Yes, it is called **`match-case`**. 

Unlike a traditional `switch` statement or basic `if-elif-else` blocks that only check simple values or true/false conditions, Python's `match-case` is much more powerful. It allows you to:
- **Check patterns:** Match specific formats or sequences.
- **Inspect data structures:** Verify the shape and type of lists, tuples, dictionaries, or objects.
- **Extract values:** Unpack data directly into variables when a pattern matches.

---

### The Scenario: Analyzing Server Logs

Imagine reading raw log lines from different services, where each line represents a specific event:
- **ETL jobs:** `etl-01 INFO job daily_sales ok 42`
- **HTTP requests:** `web-01 HTTP GET /health 200 0.01`
- **Database warnings:** `db-01 WARN connections 60`
- **Service errors:** `etl-01 ERROR job customers timeout`
- **System updates:** `bi-01 INFO dashboard sales updated`

**The Goal:** Use `match-case` to parse each log line, identify the event type, extract its details (like status codes or job names), and trigger the right response.

```text
etl-01 INFO job daily_sales ok 42
web-01 HTTP GET /health 200 0.01
db-01 WARN connections 60
web-01 HTTP GET /api/servers 200 0.12
db-01 WARN connections 95
web-01 HTTP GET /api/servers 200 2.4
etl-01 ERROR job customers timeout
web-01 HTTP POST /api/reports 500 0.30
bi-01 INFO dashboard sales updated
web-01 HTTP GET /health 200 0.01
etl-01 INFO job inventory ok 18
```

## What is `match-case`?
It is a Python statement that allows you to compare a value against various patterns and execute a block of code when a match is found.

Introduced in Python 3.10, it is based on a concept known as "Structural Pattern Matching."

It takes a value (known as the _subject_) and compares it against a series of patterns. When it finds the first pattern that fits, it executes that block of code.

While `if-elif-else` typically evaluates Boolean conditions,
`match-case` allows you to identify not only specific values ​​but also data structures, and even extract information from them.

---

markdown
## First example: the status of a request

```python
status = 500

match status:
    case 200:
        print("Successful request")
    case 404:
        print("Resource not found")
    case 500:
        print("Internal server error")
    case _:
        print("Unknown status")
```

What is happening here?
1. Python compares `status` against each `case`, from top to bottom.
2. Only the first matching `case` runs.  Unlike in other languages, you do not need a `break` statement.
3. `case _` is a wildcard that matches anything, acting as the default fallback when no other pattern fits.

## What makes it interesting

While it may look like a standard `switch-case` statement found in other programming languages, it is actually much more powerful:

| **Pattern Type**      | **Description**                                                                      |
| --------------------- | ------------------------------------------------------------------------------------ |
| **Literal Patterns**  | Matches exact, hardcoded values like numbers, strings, `True`, `False`, or `None`.   |
| **OR Patterns**       | Combines multiple patterns into a single `case` using the `\\|` operator.            |
| **Guards**            | Adds an extra `if` condition to a `case` that must be true for the pattern to match. |
| **Sequence Patterns** | Matches lists or tuples based on their length, order, and elements.                  |
| **Capture Patterns**  | Extracts values from matched data and assigns them directly to variables.            |
| **Mapping Patterns**  | Matches dictionaries by checking for specific keys and extracting their values.      |
| **Class Patterns**    | Matches instances of specific classes and extracts their attributes.                 |

---

### OR Patterns: multiple alternatives in a single `case`

OR patterns let you group several valid values into one `case` using the pipe (`|`) operator, avoiding repetitive code.
```python
status = 201

match status:
    case 200 | 201 | 204:
        print("Successful request")
    case 400 | 401 | 403 | 404:
        print("Client error")
    case 500 | 502 | 503:
        print("Server error")
    case _:
        print("Unknown status")
```

---

### Guards: an additional condition for a pattern

Guards allow you to add an extra `if` condition to a pattern within a `match-case` statement.

1. First, Python checks if the pattern matches.
2. If it matches, Python evaluates the additional condition using `if`.

The code block executes only if **both** the pattern and the condition are met.

#### Monitoring database connections

```python
connections = 95

match connections:
    case n if n < 50:
        print("Normal connection level")
    case n if n < 80:
        print("Warning: high number of connections")
    case n if n >= 80:
        print("ALERT: critical number of connections")
```

### Guards step-by-step with 95 connections

- `case n` **(Capture Pattern)**: There is no comparison happening here. Because `n` is a variable name rather than a literal value (such as a number or quoted text), Python treats it as a capture pattern. It takes the value of connections (`95`) and assigns it to `n`, effectively performing `n = connections`.

- **Evaluating failed guards**: `If` the if condition is not met, Python continues to the next `case`. With `95`, `95 < 50` evaluates to False, so it moves on. At the next case, `95 < 80` also evaluates to `False`, so it continues again.

- **Matching and executing**: When Python reaches `case n if n >= 80:`, it captures `n = 95` and evaluates `95 >= 80`. Since this is `True`, both the pattern and the guard succeed, and Python executes the corresponding block `(print("ALERT: critical number of connections"))`.

---

### Sequence Patterns: Identifying and Unpacking

Sequence patterns allow you to match and unpack ordered collections—such as lists and tuples—directly inside a `match-case` statement.

Instead of just checking if a sequence equals a specific value, Python checks its **length** and **structure**, matches fixed elements, and automatically extracts the remaining items into variables.

#### Example: Handling server event tuples

Suppose we receive a server event represented as a tuple: `("WARN", "db-01", 95)`

```python
event = ("WARN", "db-01", 95)

match event:
    case ("INFO", server, message):
        print(f"Information from {server}: {message}")
    case ("WARN", server, connections):
        print(f"Warning on {server}: {connections} connections")
    case ("ERROR", server, message):
        print(f"Error on {server}: {message}")
    case _:
        print("Unidentified event")
```

How it works:

- **Structure check:** Python verifies that `event` is a sequence (a list or tuple) containing exactly 3 elements.
- **Literal matching:** It checks if the first element matches `"INFO"`, `"WARN"`, or `"ERROR"`.
- **Variable capture:** When `"WARN"` matches at index `0`, Python unpacks the remaining elements into variables (`server = "db-01"` and `connections = 95`) so they can be used immediately inside the block.

---

### Capture Patterns: storing a matched value in a variable

A capture pattern extracts a value (or part of a data structure) and assigns it directly to a variable name when a match occurs.

```python
value = 100

match value:
    case num:
        print(f"The captured value is: {num}")
```

## How It Works

- **Assignment, Not Comparison:** `case num` does **not** check whether `value` equals the value of an existing variable named `num`. Instead, it acts as a wildcard pattern that always matches, capturing the value (`100`) and assigning it to `num` (`num = 100`).

- **Literals vs. Names:** There is a fundamental distinction in `match-case` between **literals** (e.g., `100` or `"ERROR"`) and **plain variable names** (e.g., `num`):
  - **Literals** perform value comparisons (`value == 100`).
  - **Plain variable names** capture the matched value and bind it to that variable, potentially overwriting its previous value.

  > **Note:** To match against the value of an existing variable rather than capture a new value, you must reference it through a qualified name (e.g., `Status.OK` or `config.target`).
