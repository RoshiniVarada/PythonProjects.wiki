## Workflow:

### Question 1:

*a.Analysis of Data*

1.Import the creditcard dataset.

2.Loading the features to x and y.

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/1.png)
 
3.Creating train test split

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/2.png)
 
4.SVC analysis

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/3.png)

5. KNN analysis

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/4.png)
 
*b) visualising the samples of data.*

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/5.png)
 
6.Here there are very few values for 1 class. Hence applying SMOTE oversampling technique.to visualize the samples.
 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/6.png)
 

7.Creating new model

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/7.png)
 
8.Plotting training vs test predictions

![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/8.png)
 
9.Calculating KNN accuracy
 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/9.png)


### Question 2:


1.Import the customer dataset.


*a.Report which K is the best using the elbow method.*


2.Calculate the k using the elbow method.
 
3.From the elbow method k value is identified as 5.
b. silhouette_score calculation

 

4.Training the model
 
5.Visualising the clusters
 

Question 3:
a)	Apply some Exploratory Data Analysis to draw some insight from the data,
Visualize the data and draw the model line
1.Make the necessary imports and load the data.
 
2.Checking the types.
 

3.Renaming the columns.
 
4.Dropping the unnecessary columns.
 
Printing null values
 
5.Checking the top value in precipetype.
 
6.Handling null values
 


7.Impact of precipe type vs Temperature
 
8.Convert the precipe type to int values.
 
9.Top correlated features
 
10.Individual variations
 
 
11.From the graphs plotted above we can see there is no impact of loud cover with temperature. So plotting loud cover.
 
12.Dropping loudcover.
 
13.Temperature vs windspeed and Temperature vs Apparent temperature.
 
14.Building a linear model with all the features.
 
b) Evaluate the model 
Calculating R2 score
 

              Calculating RMSE 
 

14.Building a linear model with correlated features
 
b) Evaluate the model 
Calculating R2 score
 

              Calculating RMSE 
 

Question4:
1.Do the necessary imports and load the dataset.

 
2.Checking null values.
 
3.Loading dataset
 
4.Creating function inorder to split the words in the text.
 
5.Words after splitting
 
6.Applying the count tokenizer
 
7.Applying label encoding
 
8.Analysis of features
 
9.Design tree classifier
 
10.Multinomial NB 
 
11. SVC model analysis 

Question 5:
1.Make the necessary imports and load the data.
2.Dropping the unncessary features
 
3.Analysis of Gender vs age vs survival
 

4.Comparision of pclass vs survived
 
5.Comparision of embarked vs survived.
 
6.Comparsion of Pclass,survived and gender
 
7.  
8.Removing null values.
 
9.Converting numeric to discrete
 
10.Correalted features and data types.
 
11.Converting the features to same unit
 
12.Plotting all the features to see the variation.
 
 
13.Guassian analysis
 
14.Classification report
 
15.SVC score and classification
 
16.KNN analysis
 
15.Accuracy graph
 
16.KNN score and report
 
17.KNN score for n=7
 
18.Linear SVM
 19.Non linear SVM
