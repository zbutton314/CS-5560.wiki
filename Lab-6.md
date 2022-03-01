# Description
ICP-6 covered Latent Dirichlet Allocation models and coherence scores.

# Objective
Our objective here was to tune three hyperparameters (of our choosing) for the LDA model presented in the source code. For each combination of hyperparameter values, I recorded a coherence score and identified the optimal setting (of 64 possible settings).

# Design/Implementation
First, I decided to set the alpha and eta inputs to "auto", since that option is available via the gensim LdaModel class. A value of "auto" allows the model to decide an optimal hyperparameter value at runtime, so we don't have to. By switching to "auto" from an eta value of 0.61, I immediately saw an improvement in coherence.

Secondly, I decided to tune the num_topics, passes, and decay hyperparameters. Being new to LDA, I would need to test many variations to better understand which parameters have the greatest effect on the model's results.  For now, I chose three that have simple input values (num_topics and passes are integer values, and decay lies between 0.5 and 1.0).  I employed a simple grid search of four values for each of these three parameters, resulting in 4^3 = 64 tested hyperparameter settings.  Due to time constraints, the grid search was employed via a nested for loop.

Finally, gensim's CoherenceModel class allows for four different coherence metrics - again, since this is a new concept for me, I decided to calculate all four for each hyperparameter setting. While there are more sophisticated methods available, I calculated a simple average to arrive at a single metric which hopefully combines the strengths and weaknesses of each individual coherence measure. In my testing, the baseline coherence metric (with eta changed to "auto") was Parameter Setting 29, with a value of -0.623. (Higher values represent a better coherence.) The entire tuning process took about 20 min in Google Colab.

In the end, the best-performing combination was Parameter Setting 14, with an averaged coherence value of -0.456 (may appear different without setting a random seed).  This represents 3 topics, 15 passes, and decay = 0.67. When viewing the LDA visualization, the separation between topics is impressive - they all lie in distinct regions of the multidimensional space. They are also quite large, with Topic 3 (the smallest) containing 32% of the vocabulary's tokens.

# Screenshots
* Model Build: https://github.com/zbutton314/CS-5560/blob/main/Lab6/screenshots/lab6_model_build_function.png
* Grid Search:
  * Code: https://github.com/zbutton314/CS-5560/blob/main/Lab6/screenshots/lab6_grid_search.png
  * Results: https://github.com/zbutton314/CS-5560/blob/main/Lab6/screenshots/lab6_grid_search_results.png
* Best Result:
  * Code: https://github.com/zbutton314/CS-5560/blob/main/Lab6/screenshots/lab6_best_result.png
  * Viz: https://github.com/zbutton314/CS-5560/blob/main/Lab6/screenshots/lab6_best_result_viz.png

# Video
N/A

# Conclusion
### What have you learned?
I learned how to apply an LDA model and what basic parameters are available through gensim's implementation.

### What challenges did you face?
I didn't face many challenges in this lab, since the process of hyperparameter tuning is very familiar. My main questions are related to the details of the various coherence metrics, so that will be an area of further research.
