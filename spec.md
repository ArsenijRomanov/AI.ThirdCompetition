# Overview
Based on the provided information for the vacancy, predict the average salary. You can use any classical ML model, and even ensembles. Don't use NNs or APIs.

# Description
This is the regression task - predict the salary based on vacancy.

You can use any model or preprocessing method which was discussed during the course, including different kinds of ensembles. You are not allowed to use external dataset sources. Try to minimize agents usage for your best.

After competition end, you need to provide code.

You will be scored as usual:

Basic score is 5, you will get 2/3/4 additionally if you in the top 75/50/25%. If you are below my baseline, you will get `your_score - 2`

# Evaluation
Submissions are evaluated on MAPE between the predicted probability and the observed target.

# Submission File
For each ID in the test set, you must predict a probability for the TARGET variable. The file should contain a header and have the following format:

ID,salary_mean_net  
2,0  
5,0  
6,0  
etc.
