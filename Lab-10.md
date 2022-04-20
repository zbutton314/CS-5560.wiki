# Description
For this assignment, we needed to change several hyperparameters throughout the provided sentiment analysis modeling code and evaluate the changes in model accuracy.

# Objective
The main goal was to track and evaluate model performance changes across the various configurations.  The required changes applied to the train/test split proportion, neural network layers, random dropout percentage, negative/neutral oversampling, and the model’s batch size.

# Design/Implementation
All model configurations resulted in an accuracy on the training dataset of 99.26% or above, since this is the data that the model is optimizing for.  For sake of comparison, I will only consider the models’ performance across the testing data.

The baseline/default model showed a testing accuracy of 92.08%.  When adjusting the testing dataset proportion from 30% to 20%, this accuracy increased to 93.83%.  This is likely because the model had more data to learn from in the training set, allowing it to predict more accurately on new observations.

Both layer adjustments reduced testing accuracy, in my case.  When I removed the 3rd layer (500 units), the metric predictably shrunk to 91.92%.  However, when I added a new layer (between 2 and 3, with 1000 units), the accuracy dropped again to 91.14%.  I would need to do more research to understand why this was the case.

Increasing the dropout percentage from 50% to 75% reduced accuracy to only 91.04%, which shows the penalty for ignoring such a large proportion of neural network nodes.

When I halved the sampling for negative/neutral reviews from 8000 to 4000, the testing accuracy saw its greatest reduction, to 85.33%.  This oversampling is useful when the data is highly imbalanced toward some category, so the model is able to learn equally from all types of observations.  Predictably, reducing the amount of oversampling had a significant effect on the model’s ability to predict negative and neutral cases.

Lastly, I reduced the batch size from 256 to 128, effectively cutting the number of predictions in half before allowing model weights to be updated. While this did increase performance as I expected, it was only by a meager 0.04%, (effectively no difference).  I would be interested to see how more extreme changes to batch size affect these results.


# Screenshots
- Results
  - Baseline: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_baseline.png
  - Train/Test: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_traintest.png
  - 3 Layers: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_3layers.png
  - 5 Layers: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_5layers.png
  - Dropout: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_dropout.png
  - Sampling: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_sampling.png
  - Batch Size: https://github.com/zbutton314/CS-5560/blob/main/Lab10/screenshots/ICP10_results_batchsize.png


# Video
N/A

# Conclusion
Many of the smaller conclusions from this exercise can be found above.  Overall, this was a useful way to view the practical effect of several hyperparameters, which would normally be tuned automatically within some type of grid search or randomized search.  As a data scientist, I believe it’s important to understand any hyperparameters that I am tuning, so I can make educated decisions upon seeing the results.

