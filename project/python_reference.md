# Python reference: *Think Python*

The course book, *Computational Analysis of Communication*, often assumes you already know the Python functions it uses. If you want a place to look those up, use ***Think Python*, 3rd edition, by Allen Downey**. It is free to read at [allendowney.github.io/ThinkPython](https://allendowney.github.io/ThinkPython/), it is written for people who have never programmed, and every chapter opens in Colab so you can run the examples.

**This is optional.** You do not need to read it from start to finish. Use it when a piece of Python in our notebooks does not make sense on its own.

## Which chapter for which week

| Week | What the week uses | Where to look in *Think Python* |
|---|---|---|
| 1 | Variables, functions, lists, dictionaries, loops | [Ch 2](https://allendowney.github.io/ThinkPython/chap02.html), sections 2.1, 2.4, 2.6 and 2.7 (variables, `import`, `print`, arguments); [Ch 3](https://allendowney.github.io/ThinkPython/chap03.html), sections 3.1 to 3.4 and 3.7 (writing and calling functions, parameters, repetition, reading a traceback); [Ch 9](https://allendowney.github.io/ThinkPython/chap09.html), sections 9.1 and 9.7 (lists, and looping through a list); [Ch 10](https://allendowney.github.io/ThinkPython/chap10.html), sections 10.1, 10.2 and 10.6 (dictionaries, and lists inside dictionaries) |
| 2 | Conditions for filtering rows, functions that return a value, reading errors | [Ch 5](https://allendowney.github.io/ThinkPython/chap05.html), sections 5.2 to 5.4 (true-or-false expressions, `and` / `or`, `if`); [Ch 6](https://allendowney.github.io/ThinkPython/chap06.html), sections 6.1 and 6.2 (what a function returns, and `None`); [Ch 3](https://allendowney.github.io/ThinkPython/chap03.html), section 3.7 (tracebacks, again) |
| 3 | Repeating a study many times, random numbers | [Ch 7](https://allendowney.github.io/ThinkPython/chap07.html), sections 7.3 and 7.4 (updating a variable, looping and counting); [Ch 12](https://allendowney.github.io/ThinkPython/chap12.html), section 12.6 (random numbers) |
| 4 | Files and folders, saving raw data | [Ch 13](https://allendowney.github.io/ThinkPython/chap13.html), sections 13.1, 13.2 and 13.5 (filenames and paths, f-strings, storing data); [Ch 8](https://allendowney.github.io/ThinkPython/chap08.html), section 8.6 (writing files) |
| 5 | Strings, patterns, word counts | [Ch 8](https://allendowney.github.io/ThinkPython/chap08.html), sections 8.5 and 8.7 to 8.9 (string methods, find and replace, regular expressions); [Ch 12](https://allendowney.github.io/ThinkPython/chap12.html), sections 12.1 to 12.3 and 12.7 (unique words, punctuation, word frequencies, bigrams); [Ch 18](https://allendowney.github.io/ThinkPython/chap18.html), section 18.2 (`Counter`) |
| 6 | Counting labels, pairing two lists of labels | [Ch 10](https://allendowney.github.io/ThinkPython/chap10.html), sections 10.4 and 10.5 (a dictionary of counters, looping through a dictionary); [Ch 11](https://allendowney.github.io/ThinkPython/chap11.html), sections 11.4 and 11.6 (functions that return several values, `zip`) |
| 7 | Shuffling, sets, compact loops | [Ch 12](https://allendowney.github.io/ThinkPython/chap12.html), section 12.6 (random numbers, again); [Ch 18](https://allendowney.github.io/ThinkPython/chap18.html), sections 18.1 and 18.5 (sets, list comprehensions) |
| 8 | Code that someone else can read and rerun | [Ch 4](https://allendowney.github.io/ThinkPython/chap04.html), sections 4.7 and 4.8 (a development plan, docstrings) |

*Think Python* does not cover **pandas** (tables), statistics or networks. For those, the course book is the reference: its Chapters 5 and 6 for tables, and Chapters 7 and 8 for statistics.

If you are catching up, read the Week 1 chapters first. Everything later builds on them.

## Three ways to understand one function

Asking an AI to explain a line tells you what the function does in that line. To see how it works anywhere, try these, in order:

1. **Ask Python.** Run `help(len)` or `help(str.split)` in a cell. It prints what the function takes and what it gives back.
2. **Try it on something tiny.** Make an example of your own with three items, such as `sorted(["b", "c", "a"])`. Predict the result, run it, then change one thing and run it again.
3. **Look it up.** Find the function in the *Think Python* chapter for that week, or in the official documentation at [docs.python.org](https://docs.python.org/3/).

Then ask the AI, if you still need to. You will know enough to check its answer.
