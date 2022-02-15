# Description
This was a simple ICP, to write three transformations and three actions on a PySpark dataframe from the given input data.

# Objective
The objective was to write transformations and actions that weren't used in the given source code.  I was able to pick a few from the lecture slides and easily verify their implementation through Spark documentation.

# Design/Implementation
First, I wrote a simple function to quickly output some basic information about any PySpark dataframe, to make for quicker validation. This function printed the number of rows and columns, as well as the first n rows of data (specified by the user).

My first **transformation** filtered the data to gender == "Female", my second randomly selected about 50% of rows, and my third combined these two subsets using a union.

My first **action** returned 10 randomly selected rows of data, my second printed the number of rows across the RDD, and my third saved the data to a text file in the Google Drive.

# Screenshots
* Task 1 (Display Function): https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task1_display.png
* Task 1a: https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task1a.png
* Task 1b: https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task1b.png
* Task 1c: https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task1c.png
* Task 2: https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task2.png
* Task 2c Output: 
    * https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task2c_a.png
    * https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task2c_b.png
    * https://github.com/zbutton314/CS-5560/blob/main/Lab4/screenshots/lab4_task2c_c.png

# Video
N/A

# Conclusion
### What have you learned?
I learned the basics of MapReduce and PySpark transformations/actions.  Fortunately, once you learn the syntax, most available methods are very easy to implement.

### What challenges did you face?
The primary challenge here was understanding MapReduce (although it wasn't used in my code) and the difference between a dataframe and RDD. For example, I used both the `sample` transformation (which was returned to a new dataframe object) and the `takeSample` action (which returned the result to memory). A simple `dataframe.rdd` was needed to use the latter. My initial confusion was because most Python functions/methods allow _either_ assignment or returning the result to the console, but it's an easy adjustment.