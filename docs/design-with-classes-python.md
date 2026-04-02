# Design with Classes in Python (Beginner-Friendly)

> **Who is this for?**  
> This guide is for beginners who already know Python basics (variables, functions, loops) and want to learn how to use **classes** to build better-organized programs.

---

## Table of Contents

1. [What Does "Design with Classes" Mean?](#1-what-does-design-with-classes-mean)
2. [Key Ideas in Simple English](#2-key-ideas-in-simple-english)
3. [A Real Example: TextAnalyzer and ReadabilityReport](#3-a-real-example-textanalyzer-and-readabilityreport)
4. [Functions-Only vs Class-Based Design](#4-functions-only-vs-class-based-design)
5. [When Should You Use Classes vs Functions?](#5-when-should-you-use-classes-vs-functions)
6. [Summary](#6-summary)

---

## 1. What Does "Design with Classes" Mean?

When you write a program, you are not just writing code — you are **designing a solution**. Good design means the code is easy to read, easy to fix, and easy to grow.

A **class** is a way to bundle **related data** and **related actions** together in one place. Instead of keeping many separate variables and many separate functions floating around your program, you put the things that belong together *inside* one class.

Think of it like a filing cabinet. Instead of leaving papers scattered all over your desk, you organize them into labeled folders. A class is like one of those labeled folders.

---

## 2. Key Ideas in Simple English

### Abstraction

**Abstraction** means hiding the complicated details so you can focus on the big picture.

Imagine driving a car. You turn the key and press the gas pedal — you do *not* need to know how the engine works internally. The car hides that complexity from you.

In Python, a class does the same thing. When you call `analyzer.count_words()`, you do not need to know *how* the counting is done. You just know it works.

---

### Encapsulation

**Encapsulation** means keeping the data and the actions that work on that data together in one container (the class).

For example, a `TextAnalyzer` class holds the text **and** all the tools needed to analyze that text. No outside code needs to reach inside and manually count syllables — the class takes care of itself.

This also protects your data. Because the class controls access to its own information, other parts of your program cannot accidentally mess it up.

---

### Responsibilities

Every class should have a clear **responsibility** — one main job it is supposed to do.

- `TextAnalyzer` → responsible for **reading and counting** things in the text (words, sentences, syllables)
- `ReadabilityReport` → responsible for **calculating and displaying** the readability score

If a class tries to do everything, it becomes hard to understand and hard to fix. Keeping each class focused on **one responsibility** makes your code much cleaner.

---

### Decomposition

**Decomposition** means breaking a big problem into smaller pieces.

Instead of writing one giant block of code, you identify the natural "parts" of the problem and give each part its own class or function. This is the same idea as top-down design with functions, but now you group related functions *inside* a class.

For the readability program:

```
Big problem: Analyze text and show a readability score
    ↓
TextAnalyzer  →  counts words, sentences, syllables
ReadabilityReport  →  calculates the Flesch score, prints the report
```

Each piece is small, focused, and understandable on its own.

---

## 3. A Real Example: TextAnalyzer and ReadabilityReport

Below is a small, runnable example. Read the comments — they explain every step.

```python
class TextAnalyzer:
    """
    Responsibility: count words, sentences, and syllables in a piece of text.
    """

    def __init__(self, text):
        # Store the text when we create a TextAnalyzer object
        self.text = text

    def count_words(self):
        """Return the number of words in the text."""
        return len(self.text.split())

    def count_sentences(self):
        """Return the number of sentences (counted by . ! ?)"""
        count = 0
        for char in self.text:
            if char in ".!?":
                count += 1
        return count

    def count_syllables(self):
        """Return a rough estimate of total syllables in the text."""
        total = 0
        for word in self.text.lower().split():
            total += self._syllables_in_word(word)
        return total

    def _syllables_in_word(self, word):
        """Count syllables in a single word (simplified method)."""
        vowels = "aeiou"
        count = 0
        prev_was_vowel = False
        for char in word:
            is_vowel = char in vowels
            if is_vowel and not prev_was_vowel:
                count += 1
            prev_was_vowel = is_vowel
        if word.endswith("e") and count > 1:
            count -= 1
        return max(1, count)


class ReadabilityReport:
    """
    Responsibility: calculate the Flesch Reading Ease score and display results.
    """

    def __init__(self, analyzer):
        # ReadabilityReport receives a TextAnalyzer object
        self.analyzer = analyzer

    def flesch_score(self):
        """Calculate and return the Flesch Reading Ease score."""
        words = self.analyzer.count_words()
        sentences = self.analyzer.count_sentences()
        syllables = self.analyzer.count_syllables()

        if sentences == 0 or words == 0:
            return 0.0

        score = (
            206.835
            - 1.015 * (words / sentences)
            - 84.6 * (syllables / words)
        )
        return round(score, 2)

    def display(self):
        """Print a formatted readability report."""
        score = self.flesch_score()
        words = self.analyzer.count_words()
        sentences = self.analyzer.count_sentences()
        syllables = self.analyzer.count_syllables()

        print("=== Readability Report ===")
        print(f"  Words:      {words}")
        print(f"  Sentences:  {sentences}")
        print(f"  Syllables:  {syllables}")
        print(f"  Flesch Score: {score}")

        if score >= 90:
            print("  Level: Very Easy (5th grade)")
        elif score >= 60:
            print("  Level: Standard (8th–9th grade)")
        elif score >= 30:
            print("  Level: Difficult (College level)")
        else:
            print("  Level: Very Difficult (Graduate level)")


# --- Run the program ---
sample_text = (
    "Python is a great programming language. "
    "It is easy to learn and fun to use. "
    "Many beginners start with Python."
)

analyzer = TextAnalyzer(sample_text)
report = ReadabilityReport(analyzer)
report.display()
```

### Expected output

```
=== Readability Report ===
  Words:      20
  Sentences:  3
  Syllables:  27
  Flesch Score: 85.86
  Level: Standard (8th–9th grade)
```

### What this example shows

- `TextAnalyzer` owns the text and knows how to count things. It does not print anything.
- `ReadabilityReport` receives an analyzer and uses its counts. It does not touch the text directly.
- Each class has a **single, clear responsibility** — they do not overlap.
- To add a new scoring formula (like Fog Index), you only need to add a new method to `ReadabilityReport`. Nothing else changes.

---

## 4. Functions-Only vs Class-Based Design

| Feature | Functions-Only | Class-Based |
|---|---|---|
| **How data is passed** | Pass all values as arguments every time | Data is stored inside the object; no need to pass it repeatedly |
| **Related code lives…** | Scattered across many functions | Grouped together inside one class |
| **Adding a new feature** | May need to update multiple functions | Add a method to the right class |
| **Readability** | Good for small programs | Better when the program grows |
| **Testing** | Test each function separately | Test each object and method separately |
| **When to use** | Simple tasks, short scripts | Modeling real-world "things" with data + behavior |

### Simple example: counting words

**Functions-only style:**

```python
def count_words(text):
    return len(text.split())

def count_sentences(text):
    return sum(1 for c in text if c in ".!?")

# You must pass 'text' every time
words = count_words(my_text)
sentences = count_sentences(my_text)
```

**Class-based style:**

```python
class TextAnalyzer:
    def __init__(self, text):
        self.text = text  # stored once

    def count_words(self):
        return len(self.text.split())

    def count_sentences(self):
        return sum(1 for c in self.text if c in ".!?")

# Pass 'text' only once, at creation
analyzer = TextAnalyzer(my_text)
words = analyzer.count_words()
sentences = analyzer.count_sentences()
```

Neither style is "wrong." The class-based style becomes more helpful as your program gets bigger and more complex.

---

## 5. When Should You Use Classes vs Functions?

### Use **functions** when:

- The task is simple and short (fewer than ~30 lines)
- You only need to transform input into output (like `calculate_tax(income)`)
- There is no "state" (no data to remember between steps)
- You are writing a quick script or utility

### Use **classes** when:

- You are modeling a real-world "thing" (a text, a student, a bank account)
- Multiple pieces of data belong together **and** you need actions on that data
- The program will grow and you want to keep it organized
- You want to create multiple similar objects (e.g., analyze many different texts)

### Rule of thumb

> If you find yourself passing the same variable to 3 or more functions, that variable probably wants to live inside a class.

---

## 6. Summary

| Concept | What it means in plain English |
|---|---|
| **Class** | A blueprint that bundles related data and actions together |
| **Object** | One specific "thing" made from a class blueprint |
| **Method** | A function that belongs to a class |
| **Abstraction** | Hiding complexity so you can focus on what a thing *does*, not *how* |
| **Encapsulation** | Keeping data safe and organized inside the class that owns it |
| **Responsibility** | Each class has one clear job — it does not try to do everything |
| **Decomposition** | Breaking a big problem into smaller, focused classes and methods |

---

**Next steps:**  
- Try modifying the `TextAnalyzer` to also count unique words.  
- Try adding a `fog_score()` method to `ReadabilityReport`.  
- Read about Python's `__str__` method to learn how to make objects print themselves nicely.

---

*See also: [docs/README.md](README.md) — Documentation Index*
