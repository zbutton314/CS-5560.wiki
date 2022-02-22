# Description
ICP-5 primarily covered two topics: TF-IDF and Word2Vec.

# Objective
The first objective was to find the top 10 words per document across a corpus of example text files in terms of TF-IDF values.  The second objective was to find the most similar words in each document to these Top 10 TF-IDF words, in terms of cosine similarity (after transforming via W2V).

# Design/Implementation
The first step was data collection and ingestion.  I chose to copy five Wikipedia articles relating to the word "spark".  I manually removed images, tables, and formatting in order to save each article as a plain text file.  Next, I used a simple import function to read the text and remove unwanted pieces: unicode spaces ("\xa0") and citation markers (looking like "[10]").

Next, I wrote a function to accept a Spark DF of token vectors (documents) and return the top n TF-IDF terms for each document.  I use a CountVectorizer to find the term frequency and an IDF model for scaling, before connecting the resulting values back to the original terms. By placing all these values into a Pandas data frame, I can easily find the most meaningful terms for each document.  I return the results in a dictionary, so that they are easily stored in a single data structure.  The three pieces of this objective required different input data for the function.  The first used the original words, the second used their lemmatized form, and the third used 2-grams of the raw data.

Finally, the specific goals for the second objective weren't completely clear - my interpretation was to use the entire corpus of text to find synonyms for every term appearing in the Top 10 TF-IDF lists above.  This function fits a Word2Vec model to the input Spark data frame, loops through each of the five documents, loops through each of the Top 10 most important terms for that document, and prints the Top 5 synonyms (along with cosine similarity).  The function itself accepts "mode" as an argument, which allowed me to switch easily between raw, lemmatized, and 2-gram input.

# Screenshots
* Data Import
  * Function: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_import_function.png
  * Usage: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_import_usage.png
* Task 1
  * Function: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task1_function.png
  * Raw: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task1_a.png
  * Lemmatized: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task1_b.png
  * N-Gram: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task1_c.png
* Task 2
  * Function: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task2_function.png
  * Raw: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task2_a.png
  * Lemmatized: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task2_b.png
  * N-Gram: https://github.com/zbutton314/CS-5560/blob/main/Lab5/screenshots/lab5_task2_c.png

# Video
N/A

# Conclusion
### What have you learned?
I learned how to use several components of Spark MLlib, which were absolutely essential for this lab.  Previously, my machine learning experience has lived outside the Spark ecosystem, and I was amazed at the speed of these tools.

### What challenges did you face?
The coding wasn't too much of an issue for this lab - the bigger challenge was understanding the output of the various MLlib classes and how they fed into each other. Primarily, using a low numFeatures with HashingTF resulted in very odd (and uninterpretable) output.  Once I switched to using a CountVectorizer, I started seeing the expected results for term frequencies, and I could also easily link these TF values back to the original vocabulary from the input text.