# Assignment 4 Instructions

In this assignment, you'll be following the tutorial code to generate sentences from your own text file. This homework is very easy.

## 1.
Download a dataset. You would want something pretty long, for example using a book. In the tutorial, the generated sequence was trained using "Alice in Wonderland."

Choose any book from the table below. All are free plain-text files from Project Gutenberg.

| Book | Direct `.txt` URL |
|---|---|
| Alice in Wonderland | https://www.gutenberg.org/cache/epub/11/pg11.txt |
| Frankenstein | https://www.gutenberg.org/cache/epub/84/pg84.txt |
| Sherlock Holmes | https://www.gutenberg.org/cache/epub/1661/pg1661.txt |
| The Whale | https://www.gutenberg.org/cache/epub/2701/pg2701.txt |
| Pride and Prejudice | https://www.gutenberg.org/cache/epub/1342/pg1342.txt |

You can download your chosen book directly in Python by using:

```python
import urllib.request
urllib.request.urlretrieve(
    "https://www.gutenberg.org/ebooks/11.txt.utf-8",   # replace with your chosen URL
    "alice.txt"                                        # replace with your chosen filename
)
```

Run this once before the rest of your code. Then make sure `DATA_DIR` matches the filename you saved:

```python
DATA_DIR = 'alice.txt'   # update this if you used a different book
```

## 2.
Generate a 20-character long sequence.


# Grading rubric
**Out of 100 points**

- 10 points: Load the dataset properly
- 50 points: Have the neural network train.
- 40 points: Have the neural network be able to generate some semblance of text (such as valid English words) even if the text is non-sensical or overfit.
