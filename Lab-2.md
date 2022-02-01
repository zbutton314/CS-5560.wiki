# Description
For this ICP, we needed to run five NLP tasks for a given text snippet.

# Objective
My objective was to perform POS tagging, NER, co-reference resolution, lemmatization, and parsing, without using the CoreNLP API.

# Design/Implementation
The POS tagging, NER, and lemmatization were easy enough to complete using the NLTK package.  However, while coref resolution and parsing were simple using CoreNLP, I couldn't find a suitable solution using just Python packages.  My attempt at coref resolution using spacy and neuralcoref repeatedly crashed my kernel (in Colab), and my attempt using allennlp gave an error that I was unable to resolve.  I didn't find a good parsing option either, within the time limit.

# Screenshots
* Task 1: https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task1.png
* Task 2: https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task2.png
* Task 3: 
  * https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task3a.png
  * https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task3b.png
* Task 4: https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task4.png
* Task 5: https://github.com/zbutton314/CS-5560/blob/main/Lab2/screenshots/lab2_task5.png

# Video
N/A

# Conclusion
## What have you learned?
I have learned about the power of CoreNLP, but unfortunately, several other Python packages appear to fall short.

## What challenges did you face?
As mentioned, co-reference resolution and parsing were difficult tasks outside of CoreNLP.  I will need to experiment further with the Python-native NLP packages.