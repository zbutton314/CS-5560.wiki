# Description
For this ICP, we were tasked with ingesting a small .txt file and performing three data analysis tasks on its contents.  Some code for importing the file and using some basic NLP functions was provided.

# Objective
My objective was to perform three simple tasks that better familiarized me with the basic NLTK functionality.

# Design/Implementation
First, I wrote some slightly modified data preparation code to improve on the provided example, which converted a Pandas DataFrame to text.  (The resulting object included irrelevant text, like "Empty DataFrame\nColumns:"...my version returns only the relevant string itself.) Next, I tokenized the string into `sentences` and `words`.  This was enough to complete my three tasks:

1. Find the number of words per sentence
- After tokenizing to `sentences`, I tokenized each sentence to store and plot the number of words.
2. Find the number of characters per word
- After tokenizing to `words`, I stored and plotted the length of each word.
3. Find the distribution of the parts of speech
- First, I found the part of speech for each word using `nltk.pos_tag()`.  Next, I counted the frequency of each part of speech.

# Screenshots


# Video


# Conclusion