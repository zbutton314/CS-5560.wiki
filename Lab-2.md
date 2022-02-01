# Description
For this ICP, we needed to run five NLP tasks for a given text snippet.

# Objective
My objective was to perform POS tagging, NER, co-reference resolution, lemmatization, and parsing, without using the CoreNLP API.

# Design/Implementation
The POS tagging, NER, and lemmatization were easy enough to complete using the NLTK package.  However, while coref resolution and parsing were simple using CoreNLP, I couldn't find a suitable solution using just Python packages.  My attempt at coref resolution using spacy and neuralcoref repeatedly crashed my kernel (in Colab), and my attempt using allennlp gave an error that I was unable to resolve.  I didn't find a good parsing option either, within the time limit.

# Screenshots
Task 1: 
Task 2: 
Task 3: 
Task 4: 
Task 5: 

# Video
N/A

# Conclusion
What have you learned?
I have limited experience with the nltk package, so I learned a small amount of functionality. Primarily, this lab gave me a solid overview of Google Colab, which will be a useful tool for future collaborations and workshops.

What challenges did you face?
The only real challenge I faced in ICP-1 was accessing the provided data file from Google Colab. The idea of mounting Google Drive was new to me, but it only took a couple minutes to create my data folder and load the file into Colab memory.