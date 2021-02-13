Description:

![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%204/Screenshots/Description.JPG)

Objective: To practice classification algorithms, scikit learn, and concepts related to machine learning

Design/Implementation:
The first screenshot shows my code for each problem, with comments describing what each section does.
![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%204/Screenshots/Problems.JPG)

The second screenshot shows the results from running each problem.
[15] corresponds to Problem 1. It shows that we should keep that feature, as Sex 1 (Female) was much more likely than Sex 0 (Male) to survive the Titanic.
[16] corresponds to Problem 2. The results show that the accuracy of the Naive Bayes model was approximately 31%. It also appears that our original data was not balanced, as there are many more of glass types 1, 2, and 3 than there were types 5, 6, and 7. A balanced data set would train a model more accurately.
[17] corresponds to Problem 3. The results show that the accuracy of the SVM model was approximately 38%, however it also shows that it only predicted glass type 2 correctly, and none of the other types correctly. Due to this, I do not believe accuracy score is always the best measure of a model's fit. 

![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%204/Screenshots/Results.JPG)

Video Link:
https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%204/Screenshots/2021-02-12%2023-31-17.mp4

Conclusion: Due to the fact that SVM did not predict any of the other glass types correctly, I believe that the Naive Bayes model is better even though its accuracy was worse. With a larger, balanced data set, I believe that the SVM model would perform better. I have used scikit learn only once before with a youtube tutorial, so it was beneficial to get more experience with it. I studied feature extraction and learned about K Nearest Neighbors in a Design of Experiments course last semester, so touching on that again was interesting as well.   


