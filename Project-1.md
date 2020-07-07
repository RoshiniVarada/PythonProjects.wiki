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
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/10.png)
 
3.From the elbow method k value is identified as 5.
b. silhouette_score calculation
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/11.png)
 

4.Training the model
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/12.png)
5.Visualising the clusters
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/13.png)
 

Question 3:
a)	Apply some Exploratory Data Analysis to draw some insight from the data,
Visualize the data and draw the model line
1.Make the necessary imports and load the data.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/14.png)
2.Checking the types.
 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/15.png)
3.Renaming the columns.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/16.png)
4.Dropping the unnecessary columns.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/17.png)
Printing null values
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/18.png)
5.Checking the top value in precipetype.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/19.png)
6.Handling null values
 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/20.png)

7.Impact of precipe type vs Temperature
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/21.png)
8.Convert the precipe type to int values.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/22.png)
9.Top correlated features
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/23.png)
10.Individual variations
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/24.png)
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/25.png)
 
11.From the graphs plotted above we can see there is no impact of loud cover with temperature. So plotting loud cover.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/26.png)
12.Dropping loudcover.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/27.png)
13.Temperature vs windspeed and Temperature vs Apparent temperature.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/28.png)
14.Building a linear model with all the features.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/29.png)
b) Evaluate the model 

Calculating R2 score
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/30.png)

Calculating RMSE 
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/31.png)

14.Building a linear model with correlated features
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/32.png)
b) Evaluate the model
 
Calculating R2 score
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/33.png)

Calculating RMSE 
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/34.png)

Question4:
1.Do the necessary imports and load the dataset.
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/35.png)
 
2.Checking null values.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/36.png)
3.Loading dataset
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/37.png)
4.Creating function inorder to split the words in the text.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/38.png)
5.Words after splitting
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/39.png)
6.Applying the count tokenizer
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/40.png)
7.Applying label encoding
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/41.png)
8.Analysis of features
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/42.png)
9.Design tree classifier
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/43.png)
10.Multinomial NB 
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/44.png)
11. SVC model analysis 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/45.png)

Question 5:

1.Make the necessary imports and load the data.
2.Dropping the unncessary features
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/46.png)
3.Analysis of Gender vs age vs survival
 
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/47.png)
4.Comparision of pclass vs survived
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/48.png)
5.Comparision of embarked vs survived.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/49.png)
6.Comparsion of Pclass,survived and gender
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/50.png)
7.  ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/51.png)
8.Removing null values.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/52.png)
9.Converting numeric to discrete
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/53.png)
10.Correalted features and data types.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/54.png)
11.Converting the features to same unit
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/55.png)
12.Plotting all the features to see the variation.
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/56.png)
 
13.Guassian analysis
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/57.png)
14.Classification report
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/58.png)
15.SVC score and classification
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/59.png)
16.KNN analysis
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/60.png)
17.Accuracy graph
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/61.png)
18.KNN score and report
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/62.png)
19.KNN score for n=7
 ![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/63.png)
20.Linear SVM
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/64.png)
21.Non linear SVM
![](https://github.com/RoshiniVarada/PythonProjects/blob/master/outputs/65.png)

