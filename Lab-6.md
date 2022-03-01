# Description
ICP-6 covered Latent Dirichlet Allocation models and coherence scores.

# Objective
Our object here was to tune three hyperparameters (of our choosing) for the LDA model presented in the source code. For each combination of hyperparameter values, I recorded a coherence score and identified the optimal setting (of 64 possible settings).

# Design/Implementation
First, I decided to set the alpha and eta inputs to "auto", since that option is available via the gensim LdaModel class. A value of "auto" allows the model to decide an optimal hyperparameter value at runtime, so we don't have to. By switching to "auto" from an eta value of 0.61, I immediately saw an improvement in coherence.

Secondly, I decided to tune the num_topics, passes, and decay hyperparameters. Being new to LDA, I would need to test many variations to better understand which parameters have the greatest effect on the model's results.  For now, I chose three that have simple input values (num_topics and passes are integer values, and decay lies between 0.5 and 1.0).  I employed a simple grid search of four values for each of these three parameters, resulting in 4^3 = 64 tested hyperparameter settings.  Due to time constraints, the grid search was employed via a nested for loop.

Finally, gensim's CoherenceModel class allows for four different coherence metrics - again, since this is a new concept for me, I decided to calculate all four for each hyperparameter setting. While there are more sophisticated methods available, I calculated a simple average to arrive at a single metric which hopefully combines the strengths and weaknesses of each individual coherence measure. In my testing, the baseline coherence metric (with eta changed to "auto") was Parameter Setting 29, with a value of -0.623. (Higher values represent a better coherence.) The entire tuning process took about 20 min in Google Colab.

In the end, the best-performing combination was Parameter Setting 14, with an averaged coherence value of -0.456 (may appear different without setting a random seed).  This represents 3 topics, 15 passes, and decay = 0.67. When viewing the LDA visualization, the separation between topics is impressive - they all lie in distinct regions of the multidimensional space. They are also quite large, with Topic 3 (the smallest) containing 32% of the vocabulary's tokens.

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


### What challenges did you face?

