Introduction:
This is python lab 1 report. Which is going to cover basics of python, Object oriented of programming in Python, Web scraping, Classification algorithms (Naive Bayes, SVM and KNN), multiple regression, K MEAN for unsupervised data, evaluate scores and NPL.  
Objectives:
We need to implement below task:
1)Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.
2)Concatenate two dictionaries and sort the concatenated dictionary by value.
3)Write a python program to create Library Management System (eg: Student, Book, Faculty, Department etc.) (Use class, Inheritance, Method Overriding concepts)
4)Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/and fetch the course name and overview of course.
Hint: Use BeautifulSoup package. 
5)Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features 
a.  Perform exploratory data analysis on the data set and plot different patterns (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...)
b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.
6)Choose any dataset of your choice.  Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn.
a. Report which K is the best using the elbow method.
b.  Evaluate with silhouette score or  other  scores  relevant  for  unsupervised approaches (before applying clustering cleanthe data set with the EDA learned in the class)
7)Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrw
a. Read the data from a file.
b. Tokenize the text into words and apply lemmatization technique on each word.
c. Find all the trigrams for the words.
d. Extract the top 10 of the most repeated trigrams based on their count.
e. Go through the text in the file.
f. Find all the sentences with the most repeated trigrams.
g. Extract those sentences and concatenate.
h. Print the concatenated result.
8)Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and  R2  and  also  report  if  you  saw  any  improvement before and after the EDA.
Approaches:
Question 1:
a.	Create a method called displaypowerset.
b.	Pass array of integers and length of the array.
c.	Display the subsets.
Question 2:
a.	Create two dictionaries.
b.	Concatenate dictionaries.
c.	Sort the concatenate dictionary.
Question 3:
a.	Create classes person (parent class for student and faculty), student, faculty, book and library.
b.	Inherit person to student and faculty.
c.	Override displaydetails method in student and faculty classes.
d.	Implement addBook, addStudent, addFaculty, displayBooks, displayStudents, displayFaculty, issuebooks and returnbook methods in library. 
e.	Create students, faculty, books and add them to library class and perform operations.


Question 4:
a.	Fetch the html data from the given URL.
b.	Parse the html data.
c.	Find all divs with class name courseblock.
d.	Iterate divs and fetch span with class name title and paragraph with class name courseblockdesc.
Question 5:
Dataset Description:

For this problem, we choose a data set from UCI machine learning repository. This consists of various information about more than 32562 residents. extracted from the 1994 and 1995 Current Population Surveys conducted by the U.S. Census Bureau. The data contains 15 demographic and employment related variables, both qualitative and numerical.
Steps:
a.	We firstly imported the required libraries for this problem like pandas, numpy, sklearn, seaborn, matplotlib etc.
b.	We read the .csv file using pandas and cleared the null values using dropna() function.
c.	We used LabelEncoder for Encoding Categorical features.
d.	In next step we checked the correlation between the different features using correlation. Here we showed top 10 most co-related variables.
e.	We also prepared a heat map to show different feature correlation, in this heatmap lighter color shows higher correlation as we can see.
f.	We selected top 8 most correlated features and showed a pairplot between them as shown.
g.	In next step we divided the data to target and predictor features, here we are predicting that, the salary of an employee is more than 50K or not.
h.	We have taken a user input to show the performance both for 8 top correlated features as well as for all the features. 
i.	We also divided our data to train and test in 70 % train and 30 % test data.
j.	We used various supervised classification algorithm like Naïve Bayes KNN or SVM to show the performance for each.
k.	According to user input it shows the accuracy percentage for a model, using 8 features or all the features.
Question 6:
Dataset Description:

For this problem, we used a data set obtained by recording LTE coverage data across various part of the city, like indoor, road, public vehicle etc. Data recorded both in stationary and static condition. This data is having total 30 categorical and numerical features and total 16675 data samples.
Steps:
a.	We firstly imported the required libraries for this problem like pandas, numpy, sklearn, seaborn, matplotlib etc.
b.	We read the .csv file using pandas and cleared the null values using dropna() function.
c.	We used LabelEncoder for Encoding Categorical features.
d.	In next step we checked the correlation between the different features using correlation. Here we showed top 10 most co-related variables.
e.	We normalized the data using scaler transform and finally selected top 7 most correlated features.
f.	We have taken an user input to show the performance both for 7 top correlated features as well as for all the features.
g.	We plotted the cluster size and constructed an elbow plot, to determine the number of cluster to use.
h.	For all features we got k = 3 and for top 7 features we got k = 2 as optimum number of clusters.
i.	In next step we used KMeans with cluster number 2 and 3, as well as for 7 or all features to see the performance.
j.	We reported silhouette_score as a metric to compare the performance finally.
Question 7:
Dataset Description:
For this problem, we used a dataset which was supplied in course. This is a text file named nlp_input having a total of 869 words.
Steps:
a.	We imported the required libraries for this problem like nltk, numpy etc.
b.	We opened, read the text file and save it in a file handler variable.
c.	We used sent_tokenize and word_tokenize from nltk to tokenize the text data to word tokens as well as sentence tokens.
d.	In next step we used Lemmatizer to lemmatize all the words.
e.	We printed all the  lemmatized words one by one using a for loop.
f.	Then using trigram function we find the trigrams in the tokenized word list.
g.	 In next step, we calculated the frequency distribution of all the trigrams and found the 10 most common trigrams in the text.
h.	We printed those 10 trigrams as well as saved them in another list.
i.	In next step, we traversed through the sentences, tokenized before, and if any sentence contains any of the most common trigrams, saved them in a separate list.
j.	Finally, we concatenated the list of sentences and printed the output.
Question 8:
Dataset Description:

For this problem, we used a data set obtained from UCI machine learning repository. This data comprises of around 205 samples of car data. This is having total 26 features, both type categorical and numerical. 
Steps:
a.	We firstly imported the required libraries for this problem like pandas, numpy, sklearn, seaborn, matplotlib etc.
b.	We read the .csv file using pandas and cleared the null values using dropna() function.
d.	We used LabelEncoder for Encoding Categorical features.
e.	In next step we checked the correlation between the different features using correlation. Here we showed top 10 most co-related variables.
f.	We normalized the data using scaler transform and finally selected top 5 and top 10 most correlated features to build models.
g.	We have taken an user input to show the performance both for 5 top correlated features, 10 top correlated features as well as for all the features.
h.	We divided the data to predictor and target feature set.
i.	We divided our data to an 80% and 20% ratio of training and test data set.
j.	We build 3 separate models for 5, 10 and all features and calculated MSE (mean square error) and  R2 score separately.
k.	We printed the MSE and R2 metric as per the model chosen by user
Evaluation & Discussion:
Question 5:
Naive Bays Accuracy % using all features is: 76.0 %
K nearest neighbor Accuracy % using all features is: 86.25 %
SVM Accuracy % using all features is: 75.84 %
Naive Bays Accuracy % using top 8 co-related features is: 76.0 %
K nearest neighbor Accuracy % using top 8 co-related features is: 88.61 %
SVM Accuracy % using top 8 co-related features is: 83.19 %
Question 6:
silhouette score for K = 2 using all features is --> 
0.23579779160236694
silhouette score for K = 3 using all features is --> 
0.26681106082651684
silhouette score for K = 2 using top 7 co-related features is -> 0.5032013541912241
silhouette score for K = 3 using top 7 co-related features is --> 0.3298070558592489
Question 7:
Our final output shows a nice summary of the whole documents, of around 300 words.


Question 8:
MSE for 5 predictors: 4655330.708996582
R2 score for 5 predictors: 0.7066329016044179
MSE for 10 features: 5085183.265378768
R2 score for 10 features: 0.6795446870206368
MSE for all features: 6714389.766940235
R2 score for all features: 0.5768762378970032

Conclusion:
we can conclude that, K nearest neighbor method is performing best with top 8 co-related features. we got best cluster separation performance (silhouette score) for K = 2 clusters, with top 7 co-related features. Our final output shows a nice summary of the whole documents, of around 300 words. we got MSE and R2 score performance with top 5 co-related features.



