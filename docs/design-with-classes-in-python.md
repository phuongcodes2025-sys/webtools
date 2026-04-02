# Design with Classes in Python (Beginner-Friendly)

> **Who is this for?** This guide is for students who have learned Python functions and now want to understand *classes*. No prior OOP experience needed. English is kept simple on purpose.

---

## Table of Contents

1. [What Does "Design with Classes" Mean?](#1-what-does-design-with-classes-mean)
2. [Key Terms in Simple English](#2-key-terms-in-simple-english)
3. [A Concrete Example: TextAnalyzer and ReadabilityReport](#3-a-concrete-example-textanalyzer-and-readabilityreport)
4. [Runnable Code Snippet](#4-runnable-code-snippet)
5. [When to Use Classes vs. Functions](#5-when-to-use-classes-vs-functions)
6. [Summary](#6-summary)

---

## 1. What Does "Design with Classes" Mean?

When you write a program, you have to decide *how to organize* your code. You already know one way: **functions**. You break a big task into smaller functions, each doing one job. This works well for many programs.

But sometimes, your program deals with **things** that have both *data* (information) and *actions* (things it can do). For example, a bank account has a *balance* (data) and it can *deposit* or *withdraw* money (actions). Keeping that data and those actions together in one place is what a **class** does.

"Design with Classes" means choosing how to group your data and actions into classes so that your program is easier to read, change, and reuse. It is a way of thinking about your program before you write a single line of code.

---

## 2. Key Terms in Simple English

### Abstraction

**Abstraction** means hiding the complicated details and showing only what the user needs to know.

Think of a TV remote. You press the volume button and the TV gets louder. You do not need to know the electronics inside. The remote *abstracts* those details away.

In code, a class can have a method called `get_score()`. The user calls it and gets a number. They do not need to know *how* the score was calculated — that detail is hidden inside the class.

---

### Encapsulation

**Encapsulation** means putting related data and actions *together in one place* and protecting that data from being changed by accident.

Imagine a capsule (a pill). Everything inside is kept together and protected by the outer shell. A class is like that capsule. The data (called **attributes**) and the actions (called **methods**) live inside the class. Code outside the class cannot accidentally change internal data unless the class allows it.

---

### Responsibility

**Responsibility** means deciding *what each class is in charge of*.

A well-designed class has one clear job. For example:
- A `TextAnalyzer` class is responsible for counting words, sentences, and syllables.
- A `ReadabilityReport` class is responsible for displaying the results nicely.

When each class has a clear responsibility, it is much easier to find bugs. If the score is wrong, you look in `TextAnalyzer`. If the display looks wrong, you look in `ReadabilityReport`.

---

### Decomposition

**Decomposition** means breaking a big problem into smaller parts that can work together.

You already know this idea from top-down design with functions. With classes, you do the same thing but at a higher level. Instead of breaking a problem into *functions*, you break it into *classes*, each with its own group of functions (methods).

For example, a text readability program can be decomposed into:
- `TextAnalyzer` — reads and counts things in the text
- `ReadabilityReport` — calculates and displays the score

These two classes work together to solve the whole problem.

---

## 3. A Concrete Example: TextAnalyzer and ReadabilityReport

Let's say you are building a program that reads a piece of text and tells you how easy it is to read (this is called a *readability score*).

### Without Classes (Functions Only)

You would have a collection of separate functions floating around:

```
get_text()
count_words(text)
count_sentences(text)
count_syllables(text)
compute_flesch_score(sentences, words, syllables)
display_results(score, sentences, words, syllables)
main()
```

This works, but notice: `sentences`, `words`, and `syllables` must be passed between functions again and again. Every function needs to know about every piece of data. As the program grows, this gets messy.

---

### With Classes

You group related data and actions together:

**`TextAnalyzer` class** — responsible for understanding the text:
- *Stores*: the original text, word count, sentence count, syllable count
- *Can do*: count words, count sentences, count syllables

**`ReadabilityReport` class** — responsible for the score and display:
- *Stores*: the analyzer it uses, the formula chosen
- *Can do*: compute the Flesch score, display results

Now the data and the actions that belong together live in the same place. You do not pass `sentences` and `words` around — they are already inside `TextAnalyzer`.

---

## 4. Runnable Code Snippet

Here is a small, complete example you can copy and run in Python 3:

```python
class TextAnalyzer:
    """Analyzes a piece of text: counts words, sentences, and syllables."""

    def __init__(self, text):
        self.text = text
        self.word_count = len(text.split())
        self.sentence_count = self._count_sentences()
        self.syllable_count = self._count_syllables()

    def _count_sentences(self):
        count = 0
        for char in self.text:
            if char in ".!?":
                count += 1
        return max(count, 1)  # at least 1

    def _count_syllables(self):
        total = 0
        for word in self.text.split():
            total += self._syllables_in_word(word.lower())
        return total

    def _syllables_in_word(self, word):
        vowels = "aeiou"
        count = 0
        prev_vowel = False
        for ch in word:
            is_vowel = ch in vowels
            if is_vowel and not prev_vowel:
                count += 1
            prev_vowel = is_vowel
        if word.endswith("e"):
            count -= 1
        return max(count, 1)


class ReadabilityReport:
    """Uses a TextAnalyzer to compute and display a readability score."""

    def __init__(self, analyzer):
        self.analyzer = analyzer

    def flesch_score(self):
        a = self.analyzer
        if a.word_count == 0:
            return 0.0
        avg_words_per_sentence = a.word_count / a.sentence_count
        avg_syllables_per_word = a.syllable_count / a.word_count
        return 206.835 - 1.015 * avg_words_per_sentence - 84.6 * avg_syllables_per_word

    def display(self):
        a = self.analyzer
        score = self.flesch_score()
        print("=== Readability Report ===")
        print(f"Words     : {a.word_count}")
        print(f"Sentences : {a.sentence_count}")
        print(f"Syllables : {a.syllable_count}")
        print(f"Flesch    : {score:.1f}")
        if score >= 70:
            print("Level     : Easy to read")
        elif score >= 50:
            print("Level     : Moderately difficult")
        else:
            print("Level     : Difficult")


# --- Run it ---
sample = "The cat sat on the mat. It was a fat cat. The cat ate a rat."
analyzer = TextAnalyzer(sample)
report = ReadabilityReport(analyzer)
report.display()
```

**Expected output:**
```
=== Readability Report ===
Words     : 16
Sentences : 3
Syllables : 16
Flesch    : 116.8
Level     : Easy to read
```

> **Try it yourself:** Paste the code into [https://python.org/shell](https://www.python.org/shell/) or any Python 3 environment and run it.

---

## 5. When to Use Classes vs. Functions

Both approaches are valid. Here is a simple guide:

| Situation | Use Functions | Use a Class |
|---|---|---|
| Simple, one-time task (e.g., calculate one number) | ✅ Yes | Not needed |
| Multiple pieces of data belong together | — | ✅ Yes |
| Same data is used by many actions | — | ✅ Yes |
| You need multiple copies of the same thing (e.g., analyze 3 different texts) | Harder | ✅ Much easier |
| Code is short and straightforward | ✅ Yes | Might be overkill |
| You want to hide internal details from the rest of the program | — | ✅ Yes |
| Beginners learning Python for the first time | ✅ Start here | Learn after functions |

### The Simple Rule

> If you find yourself passing the **same group of variables** into many different functions, that is a good sign those variables and functions belong together in a **class**.

For example, if you keep passing `sentences`, `words`, and `syllables` into `computeScore()`, `displayResults()`, and `saveToFile()`, those three values and those three functions probably belong in one class.

---

## 6. Summary

| Concept | What it means in plain English |
|---|---|
| **Class** | A blueprint that groups related data and actions together |
| **Object** | One specific thing made from a class blueprint |
| **Attribute** | A piece of data stored inside an object (e.g., `word_count`) |
| **Method** | An action the object can do (e.g., `display()`) |
| **Abstraction** | Hiding complicated details; showing only what is needed |
| **Encapsulation** | Keeping data and actions together and protected |
| **Responsibility** | Each class has one clear job |
| **Decomposition** | Breaking a big problem into smaller classes that work together |

Classes are not always better than functions. They are a **tool**. Learn when to use them, and your programs will be easier to read, change, and grow.

---

*Part of the [webtools](../README.md) project documentation.*
