# Chapter 10 – Design with Classes in Python

> **Who is this for?** Anyone who is new to Python and just starting to learn about object-oriented programming (OOP). No prior experience with classes is needed.

---

## Chapter Objectives

By the end of this chapter, you should be able to:

- **10.1** Determine the attributes and behavior of a class of objects, choose appropriate data structures, and list the methods (with parameters and return types)
- **10.2** Define classes to model different object types, including operations for comparison, external storage transfer, and string representations
- **10.3** Define a class for a two-dimensional grid data structure
- **10.4** Use inheritance and polymorphism when developing classes

---

## 10.1 – What is a Class? Attributes, Behavior, and Methods

### The Big Idea

Think about a **student at a school**. Every student has a name, an ID number, an age, and a list of grades. Every student can also *do* things — like calculate their average grade, or show their information on screen.

In Python, a **class** is a blueprint for creating objects just like that. If "Student" is the blueprint, then each individual student (Alice, Bob, etc.) is an **object** (also called an **instance**) made from that blueprint.

### Attributes vs. Behavior

- **Attributes** are the *data* or *characteristics* an object has. For a Student: `name`, `student_id`, `age`, `grades`.
- **Behavior** is what the object can *do*. For a Student: calculate average, display info.
- Behavior is implemented through **methods** — functions that belong to a class.

### Choosing Data Structures

Before you write any code, think about what type each attribute should be:

| Attribute     | Good choice | Why                                      |
|---------------|-------------|------------------------------------------|
| `name`        | `str`       | It's text                                |
| `student_id`  | `str`       | IDs sometimes start with 0 or have letters |
| `age`         | `int`       | Whole number                             |
| `grades`      | `list`      | Holds multiple numbers                   |

Picking the right data structure early saves a lot of headaches later.

### Listing Methods (with Parameters and Return Types)

A well-designed method has a clear **purpose**, defined **inputs (parameters)**, and a known **output (return type)**. Here's a simple plan written out before coding:

| Method name           | Parameters         | Returns  | What it does                        |
|-----------------------|--------------------|----------|-------------------------------------|
| `get_average()`       | none               | `float`  | Returns the average of all grades   |
| `add_grade(score)`    | `score: int`       | `None`   | Adds a grade to the list            |
| `display_info()`      | none               | `None`   | Prints student info to the screen   |

### Example Code

```python
class Student:
    def __init__(self, name, student_id, age):
        self.name = name            # str
        self.student_id = student_id  # str
        self.age = age              # int
        self.grades = []            # list of int/float

    def add_grade(self, score):
        """Adds a grade to this student's record."""
        self.grades.append(score)

    def get_average(self):
        """Returns the student's average grade, or 0.0 if no grades yet."""
        if len(self.grades) == 0:
            return 0.0
        return sum(self.grades) / len(self.grades)

    def display_info(self):
        """Prints the student's name, ID, age, and average grade."""
        print(f"Name: {self.name}")
        print(f"ID:   {self.student_id}")
        print(f"Age:  {self.age}")
        print(f"Avg:  {self.get_average():.2f}")


# Creating objects from the class
alice = Student("Alice", "S001", 20)
alice.add_grade(85)
alice.add_grade(92)
alice.display_info()
```

**Output:**
```
Name: Alice
ID:   S001
Age:  20
Avg:  88.50
```

### Why This Matters

Planning attributes, data types, and method signatures *before* writing the full code is a habit that saves time. It's like drawing a blueprint before building a house — you catch problems early, while they're still easy to fix.

---

## 10.2 – Defining Classes with Comparison, Storage, and String Representations

### The Big Idea

Once you know how to build a basic class, the next step is making it more useful. Three common things you'll want a class to do are:

1. **Compare** two objects (e.g., which student has a higher average?)
2. **Save and load** objects (e.g., store data to a file and read it back)
3. **Display nicely** (e.g., when you `print` an object, show something meaningful)

### 1. Comparison Methods

Python lets you define how objects should be compared using special methods called **dunder methods** (short for "double underscore"). The most common ones are:

| Method       | Triggered by | Example                     |
|--------------|--------------|-----------------------------|
| `__eq__`     | `==`         | `student1 == student2`      |
| `__lt__`     | `<`          | `student1 < student2`       |

```python
class Student:
    def __init__(self, name, student_id, age):
        self.name = name
        self.student_id = student_id
        self.age = age
        self.grades = []

    def add_grade(self, score):
        self.grades.append(score)

    def get_average(self):
        if len(self.grades) == 0:
            return 0.0
        return sum(self.grades) / len(self.grades)

    def __eq__(self, other):
        """Two students are equal if they have the same student ID."""
        return self.student_id == other.student_id

    def __lt__(self, other):
        """A student is 'less than' another if their average grade is lower."""
        return self.get_average() < other.get_average()


alice = Student("Alice", "S001", 20)
alice.add_grade(85)
alice.add_grade(92)

bob = Student("Bob", "S002", 21)
bob.add_grade(70)
bob.add_grade(75)

print(alice == bob)   # False — different IDs
print(bob < alice)    # True — Bob's average (72.5) is less than Alice's (88.5)
```

### 2. External Storage (Saving to and Loading from a File)

In the real world, you don't want your data to disappear when the program ends. The solution is to save it to a file. A simple way to do this is to convert an object to a plain dictionary and save it as **JSON**.

```python
import json

class Student:
    def __init__(self, name, student_id, age):
        self.name = name
        self.student_id = student_id
        self.age = age
        self.grades = []

    def add_grade(self, score):
        self.grades.append(score)

    def get_average(self):
        if len(self.grades) == 0:
            return 0.0
        return sum(self.grades) / len(self.grades)

    def to_dict(self):
        """Converts this student object into a plain dictionary."""
        return {
            "name": self.name,
            "student_id": self.student_id,
            "age": self.age,
            "grades": self.grades
        }

    @classmethod
    def from_dict(cls, data):
        """Creates a Student object from a plain dictionary."""
        student = cls(data["name"], data["student_id"], data["age"])
        student.grades = data["grades"]
        return student

    def save_to_file(self, filename):
        """Saves this student's data to a JSON file."""
        with open(filename, "w") as f:
            json.dump(self.to_dict(), f)

    @classmethod
    def load_from_file(cls, filename):
        """Loads a student from a JSON file and returns a Student object."""
        with open(filename, "r") as f:
            data = json.load(f)
        return cls.from_dict(data)


# Save
alice = Student("Alice", "S001", 20)
alice.add_grade(85)
alice.add_grade(92)
alice.save_to_file("alice.json")

# Load
loaded_alice = Student.load_from_file("alice.json")
print(loaded_alice.name)        # Alice
print(loaded_alice.get_average())  # 88.5
```

### 3. String Representations

When you `print` an object in Python without a `__str__` method, you get something unhelpful like `<__main__.Student object at 0x...>`. Defining `__str__` fixes this.

```python
class Student:
    def __init__(self, name, student_id, age):
        self.name = name
        self.student_id = student_id
        self.age = age
        self.grades = []

    def add_grade(self, score):
        self.grades.append(score)

    def get_average(self):
        if len(self.grades) == 0:
            return 0.0
        return sum(self.grades) / len(self.grades)

    def __str__(self):
        """Returns a human-friendly string for print()."""
        return f"Student({self.name}, ID={self.student_id}, Avg={self.get_average():.2f})"

    def __repr__(self):
        """Returns a developer-friendly string, useful when debugging."""
        return f"Student(name={self.name!r}, student_id={self.student_id!r}, age={self.age})"


alice = Student("Alice", "S001", 20)
alice.add_grade(85)
alice.add_grade(92)

print(alice)       # Student(Alice, ID=S001, Avg=88.50)
print(repr(alice)) # Student(name='Alice', student_id='S001', age=20)
```

### Why This Matters

These three capabilities — comparing, storing, and displaying — are things almost every real program needs. Building them into your class makes it self-contained and much more useful in practice.

---

## 10.3 – A Class for a Two-Dimensional Grid

### The Big Idea

A **grid** is a table of rows and columns — like a spreadsheet, a chessboard, or a tic-tac-toe board. In Python, a 2D grid is typically represented as a **list of lists**.

Let's build a `Grid` class that wraps this structure and provides helpful methods.

### Example Code

```python
class Grid:
    def __init__(self, rows, cols, default_value=0):
        """Creates a rows x cols grid, filled with default_value."""
        self.rows = rows
        self.cols = cols
        self.data = [[default_value] * cols for _ in range(rows)]

    def get(self, row, col):
        """Returns the value at position (row, col)."""
        return self.data[row][col]

    def set(self, row, col, value):
        """Sets the value at position (row, col)."""
        self.data[row][col] = value

    def __str__(self):
        """Prints the grid in a readable table format."""
        lines = []
        for row in self.data:
            lines.append(" ".join(str(cell) for cell in row))
        return "\n".join(lines)


# Create a 3x3 grid with all zeros
board = Grid(3, 3, default_value=0)

# Place some values
board.set(0, 0, 1)
board.set(1, 1, 2)
board.set(2, 2, 3)

print(board)
```

**Output:**
```
1 0 0
0 2 0
0 0 3
```

### Real-World Uses

- **Games:** Tic-tac-toe, minesweeper, Sudoku boards
- **Images:** A grid where each cell holds a pixel color value
- **Maps / Mazes:** Each cell is a floor tile or a wall
- **Spreadsheets:** Rows and columns of data

### Why This Matters

Building a `Grid` class teaches you how to manage complex, nested data structures through a clean interface. Users of the class don't need to think about the inner `list of lists` — they just call `get()` and `set()`.

---

## 10.4 – Inheritance and Polymorphism

### The Big Idea

Imagine you're building a program for a school. You already have a `Person` class. Now you need a `Student` class and a `Teacher` class. Both have a `name` and `age`, but they also have their own unique features.

**Inheritance** lets you create a new class (the *child*) that automatically gets all the attributes and methods of an existing class (the *parent*), so you don't repeat yourself.

**Polymorphism** means that different classes can have a method with the *same name*, but each class implements it differently. Python automatically calls the right version depending on the object.

### Inheritance Example

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return f"Hi, I'm {self.name} and I'm {self.age} years old."


class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)   # Reuse Person's __init__
        self.student_id = student_id
        self.grades = []

    def add_grade(self, score):
        self.grades.append(score)

    def get_average(self):
        if len(self.grades) == 0:
            return 0.0
        return sum(self.grades) / len(self.grades)


class Teacher(Person):
    def __init__(self, name, age, subject):
        super().__init__(name, age)   # Reuse Person's __init__
        self.subject = subject

    def teach(self):
        return f"{self.name} is teaching {self.subject}."


alice = Student("Alice", 20, "S001")
mr_smith = Teacher("Mr. Smith", 45, "Python")

print(alice.greet())      # Hi, I'm Alice and I'm 20 years old.
print(mr_smith.greet())   # Hi, I'm Mr. Smith and I'm 45 years old.
print(mr_smith.teach())   # Mr. Smith is teaching Python.
```

`Student` and `Teacher` both inherit `greet()` from `Person` — no need to write it twice.

### Polymorphism Example

Now let's say both `Student` and `Teacher` need an `introduce()` method, but the message should be different for each:

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        return f"I'm {self.name}."


class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    def introduce(self):
        return f"I'm {self.name}, a student with ID {self.student_id}."


class Teacher(Person):
    def __init__(self, name, age, subject):
        super().__init__(name, age)
        self.subject = subject

    def introduce(self):
        return f"I'm {self.name}, a teacher of {self.subject}."


people = [
    Student("Alice", 20, "S001"),
    Teacher("Mr. Smith", 45, "Python"),
    Student("Bob", 21, "S002"),
]

for person in people:
    print(person.introduce())
```

**Output:**
```
I'm Alice, a student with ID S001.
I'm Mr. Smith, a teacher of Python.
I'm Bob, a student with ID S002.
```

Even though the loop calls `introduce()` the same way on every object, Python automatically uses the right version — that's polymorphism in action.

### Why This Matters

- **Inheritance** avoids duplicating code. Common logic lives in one place (the parent class).
- **Polymorphism** makes your code flexible. You can treat different object types uniformly and let each one handle the details its own way.
- Together, they make it easy to **extend** your program: adding a new type (like `Librarian`) just means creating a new child class — no need to change existing code.

---

## Quick Summary

| Objective | Key Skill | Real-life Analogy |
|-----------|-----------|-------------------|
| 10.1 | Plan attributes, data types, and methods before coding | Drawing a blueprint before building |
| 10.2 | Add comparison, file save/load, and `__str__` to classes | A contact card that can be compared, saved, and printed |
| 10.3 | Build a Grid class to manage 2D data | A spreadsheet you control with `get`/`set` |
| 10.4 | Use inheritance to share code; polymorphism for flexible behavior | Family members who share traits but each act in their own way |

---

*This document is part of the Web Tools learning project. For more, see the [project website](https://phuongcodes2025-sys.github.io/webtools/).*
