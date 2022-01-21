# Description
For this ICP, we were tasked with ingesting a small .txt file and performing three data analysis tasks on its contents.  Some code for importing the file and using some basic NLP functions was provided.

# Objective
My objective was to perform three simple tasks that better familiarized me with the basic NLTK functionality.

# Design/Implementation
First, I wrote some slightly modified data preparation code to improve on the provided example, which converted a Pandas DataFrame to text.  (The resulting object included irrelevant text, like "Empty DataFrame\nColumns:"...my version returns only the relevant string itself.) Next, I tokenized the string into `sentences` and `words`.  This was enough to complete my three tasks:

1. Find the number of words per sentence
- After tokenizing to `sentences`, I tokenized each sentence to store the number of words.
2. Find the number of characters per word
- After tokenizing to `words`, I stored and plotted the length of each word.
3. Find the distribution of the parts of speech
- First, I found the part of speech for each word using `nltk.pos_tag()`.  Next, I counted the frequency of each part of speech.

# Screenshots
* Task 1: https://github.com/zbutton314/CS-5560/blob/main/Lab1/screenshots/lab1_task1.png
* Task 2: https://github.com/zbutton314/CS-5560/blob/main/Lab1/screenshots/lab1_task2.png
* Task 3: https://github.com/zbutton314/CS-5560/blob/main/Lab1/screenshots/lab1_task3.png

# Video
N/A

# Conclusion
### What have you learned?
I have limited experience with the `nltk` package, so I learned a small amount of functionality.  Primarily, this lab gave me a solid overview of Google Colab, which will be a useful tool for future collaborations and workshops.

### What challenges did you face?
The only real challenge I faced in ICP-1 was accessing the provided data file from Google Colab. The idea of mounting Google Drive was new to me, but it only took a couple minutes to create my data folder and load the file into Colab memory.