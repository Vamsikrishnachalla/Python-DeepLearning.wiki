# Welcome to Python Lab assignment 3 Wiki!!

[Source Code](https://github.com/Vamsikrishnachalla/Python-DeepLearning/tree/master/lab3/Source/assignment3)

[Documentation](https://github.com/Vamsikrishnachalla/Python-DeepLearning/tree/master/lab3/documentation)

[Python LAB 3 Report](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/python3report.pdf)

## Objective:
### Perform various operations using machine learning mechanisms.
Problem 1: To perform linear discriminant analysis on the dataset of our choice

Problem 2: To implement SVM classification with linear and Rbf kernel.

Problem 3: To tokenize, lemmatize content from an input file and to find top five bigrams from them and also find the sentences that contain the top 5 bigrams.

Problem 4: Analysis over K-nearest neighbours algorithm.

## Features:
### In this assignment we access both python inbuilt features and by also installing required packages

1.	Access scikit learn to import linear discriminant analysis package to generate the model

2.	Access scikit learn package to fit svm classifier 

3.	Access nltk package to perform various operations like tokenization, lemmatization, generating bigrams.

4.	Access sklearn to perform K means nearest algorithm analysiss.

## Configuration:

Software used: Python 3.4

IDE: PyCharm

## Input / Output:
### 1.	Program for performing linear discriminant analysis on the Data set we choose:
Accuracy generated with LDA:

![1](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro12.PNG)

Accuracy generated over Logistic regression:

![2](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro11.PNG)

Lda scatter plot:

![3](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro13.PNG)

### 2.	Program to perform support vector classification on linear kernel and rbf kernel:

![4](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro2.PNG)

### 3.	Program to take input text file and perform lemmatization, tokenization, generating bigrams and searching for the sentences with top 5 bigrams:

![5](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro31.PNG)

![6](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro32.PNG)

### 4.	Program to perform K Nearest Neighbours to generate accuracy for one cluster and 50 clusters over the given data set:

![7](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro41.PNG)

![8](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro42.PNG)

## Implementation:

### Program 1:

from sklearn.linear_model import LogisticRegression

from sklearn.metrics import accuracy_score

from sklearn.model_selection import train_test_split

from sklearn.datasets import load_digits

from sklearn.discriminant_analysis import LinearDiscriminantAnalysis

import matplotlib.pyplot as plot

""Loading the digits data into variable

db=load_digits()

ctn=db.data

ar1=db.target

sl, sw, pl, pw = train_test_split(ctn, ar1, test_size=0.2, random_state=30)

""Now let us perform LDA

ldperform = LinearDiscriminantAnalysis()

""Here we are performing regression with logistic orientation #logistic=LogisticRegression()

a = ldperform.fit(sl,pl)

yprediction = ldperform.predict(sw) 

""logistic.fit(sl, pl)

""Now here we perform outcome predicting process.

yprediction=ldperform.predict(sw)

""let us Calculate accuracy score with applyication of LinearDiscriminantAnalysis model

print("Accuracy of Linear discriminant analysis:", accuracy_score(yprediction, pw))

plot.figure()

col = ['green', 'red', 'blue']

for x, y, z in zip(col, [0, 1, 2], db):

    plot.scatter(a[ar1 == y, 0], a[ar1 == y, 1], alpha=.8, color=x,label=z

plot.legend(loc='best', shadow=False, scatterpoints=1)

plot.title('Linear Discriminant Analysis results performed on Iris data set:')

plot.show()


### output and analysis of Program 1:

Accuracy generated with LDA:

![a](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro12.PNG)

Accuracy generated over Logistic regression:

![s](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro11.PNG)

Lda scatter plot:

![d](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro13.PNG)

In the case of both logistic regression and LDA I.E., Linear discriminant analysis, two of them are from the linear_model. Both have similarities, but their actual difference tolls up when we perform the bit and the way we access the parameters. Quite often, Logistic regression is preferred over LDA as it is very much robust in nature. But in the case, when we have all the requirements to perform classification LDA performs better over Logistic regression.

### Program 2:

from sklearn import svm

from sklearn import datasets

from sklearn import metrics

from sklearn.model_selection import train_test_split

""Default data set from the available, digits is being loaded

iris = datasets.load_digits()

""loading data into the variable

xload = iris.data

""loading target into the variable

yload = iris.target

""We are going to divide the test data and training data in

xtrainer, xtesting, ytrainer, ytesting = train_test_split(xload, yload, test_size=0.2)

print("Support Vector Machine classification with Linear Model :")

""We are Creating model for Support vector machine  with linear_kernel

linearkernel = svm.SVC(kernel="linear")

linearkernel.fit(xtrainer, ytrainer)

yprediction = linearkernel.predict(xtesting)

print("The accuracy that is obtained for support vector machine classification with Linear kernel: %.3f" % metrics.accuracy_score(ytesting, yprediction))

print("\n Support vector machine classification with rbf kernel Model :")

""Creating  model for Support Vecctor Machinde using RBF_kernel

rbfmodel = svm.SVC(kernel="rbf")

""Fitting the data

rbfmodel.fit(xtrainer, ytrainer)

yprediction = rbfmodel.predict(xtesting)


""Checking the accuracy score on comparing ytesting data  and ypredicting data

print("The accuracy score that is obtained for Support Vector Machine Classification using RBF_kernel is : %.3f" % metrics.accuracy_score(ytesting, yprediction))

## Output analysis of program 2:

![f](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro2.PNG)

The accuracy of SVM classification over linear kernel:0.972

The accuracy of SVM classification over RBF kernel:0.356

From the data above, it suggests that linear kernel is better suitable than rbf kernel to predict the data model for the iris data set. But we may not confirm the same for the other data sets. In general we know that, when the features are more, linear kernel outperforms over rbf kernel as there is no need of high dimensional space to predict the features. But this doesn’t mean that it becomes true in all the cases as a properly tuned rbf kernel can never outperform linear kernel as well. 


### Program 3:

from nltk.stem import WordNetLemmatizer

from nltk.tokenize import word_tokenize,sent_tokenize

from nltk.collocations import ngrams

from nltk.util import bigrams

import collections

from collections import Counter

import nltk

from operator import itemgetter


""Opening the input text file with read mode.

f = open("task4.txt", "r")

""Reading the text file

contentsoffile = f.read()

""Printing the contents of the file

print("Contents of the file:","\n", contentsoffile)

print("----------------------------------------------------")

print("-----------------------------------------------------")


""Performing word lemmatization

lem = WordNetLemmatizer()

""Tokenizing the contents of the file.

words = word_tokenize(contentsoffile)

print("Lemmatization with verb form of the words:")

for word in words:

  print(lem.lemmatize(word, pos='v'))

print("-----------------------------------------------------")

print("-----------------------------------------------------")

print("Performing bi-gram on the text:")

cp = word_tokenize(contentsoffile)

li = []

""Accessing ngram function to find bigrams from the given text.

bigramfinder = ngrams(cp, 2)

for a in bigramfinder:

    li.append(a)

print(li)

print("-----------------------------------------------------")

print("-----------------------------------------------------")


""Using counter function to cpunt the number of occurances of each bigram.

word_count = Counter(li)

print(" Calculating the word frequency of Bi-Gram:")

print(word_count)

print("-----------------------------------------------------")

print("-----------------------------------------------------")

print("Finding the top 5 bigrams:")

freqcnt = nltk.FreqDist(li)

tf = freqcnt.most_common(5)

""Printing top five bigrams  which are found out using most_common function.

print(tf)

with open('task4.txt' , 'r') as file:

    ln = file.readlines()

fit= ''

for mp in ln:

    fit= fit + mp

senti = sent_tokenize(fit)

rep_sent1 = []


for sentences in senti:

    for word,words in li:

        for ((cp, mp), l) in tf:

            if (word, words == cp, mp):

                rep_sent1.append(sentences)


"" Printing the lines of text that contain the most common top five bigrams.

print("-----------------------------------------------------")

print("-----------------------------------------------------")

print ("\n Summarising the text and finding out the lines with top five bigrams")

fc = nltk.FreqDist(rep_sent1)

fff = fc.most_common(5)

for ke,val in fff:

    print("\n",ke)

### Output and analysis of Program 3:

![x](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro31.PNG)

![z](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro32.PNG)

Here in this program, we use various parts of nltk package to perform operations on the input file. For example, we use nltk.tokenize to perform tokeinization of words. In the same way, perform lemmatization and then generate bigrams from the lemmatized words. Then we find out the most common top 5 bigrams from them and compare with every sentence of the output file and then print out the sentences that contain the top five bigrams.

### Program 4:

from sklearn.metrics import accuracy_score

from sklearn.model_selection import train_test_split

from sklearn import neighbors,datasets

""loading the default dataset IRIS.

k1 = datasets.load_iris()

""loading data into the variable

k2 = k1.data

""Loading target into the variable

labd1=k1.target

""Here we define and divide test data to 20% and training data at 80%

xtrainer, xtester, ytraining, ytesting = train_test_split(k2, labd1, test_size=0.2, random_state=42)

"" Here we are seen setting the n-neighbours to the perform KNN

knn = neighbors.KNeighborsClassifier(n_neighbors=1)

knn.fit(xtrainer, ytraining)

""Now let us perform prediction

yprediction=knn.predict(xtester)


""now we perform accuracy calculation over knn algorithm

print(" Accuracy for (k = 1) ", accuracy_score(yprediction, ytesting))

### We run the above code again with new number of clusters with k = 50.

### Output and analysis of program 4:

Name itself suggests what k-means is. Data at n points is clustered in k clusters, in which each of the data item belongs to the cluster with the nearest mean. Here we have considered different number of clusters to check on the accuracy. Firstly, we considered 1 cluster and later we considered 50 clusters and performed k-means clustering to verify the performance of accuracy. 

![q](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro41.PNG)

![w](https://github.com/Vamsikrishnachalla/Python-DeepLearning/blob/master/lab3/documentation/pro42.PNG)

## Deployment and Limitations:

•	In the first part of the assignment, we have written a program in Pycharm, performing linear discriminant analysis on the considered iris dataset.  The major limitation here is that we are performing the analysis by considering a small data set relative to the real time datasets. When the analysis is performed on large data sets, the results might vary considering the performance on the data set that is considered now. 

•	In the second part, we have written program to perform Support vector classification in this case. I have taken the case as mentioned in the question i.e., 20%test data and 80% training data. SVM classification is performed on both linear kernel and non-linear kernel i.e., rbf kernel. For the data set considered here, linear kernel based svm classification outperforms over the non-linear rbf kernel based svm classification. The main limitation might be the considered data set. Here we see that we have considered iris dataset which has four features like sepal length, width etc. In this case, where the features are constrained to a certain number, linear kernel might have outperformed in accuracy for svm classification. But it may vary during other data sets with larger amounts of data.

•	In the third part, we have written program to perform various operations using nltk package on the file taken as input. The input file consists of text data. From nltk package we import various functions to tokenize the data, lemmatize the tokens and then also to find bigrams from the lemmatized data and perform a counter operation to find the frequency of each bigram. After that we check for the top 5 bigrams and return the sentences that contain them. I personally don’t see limitation on this program. One limitation might be the size of the text file. If the text file is of large size, say 20gb, it might create a computational challenge to the system due to it unnatural size of enormous data.

•	In the fourth part, we are intended to perform K-means clustering on the considered dataset. We perform K-means clustering with different cluster sizes, say 1 and 50. And then note the various changes that occur when the number of clusters change. We find a great change in accuracy in both the cases of different number of clusters. Accuracy changes drastically here when the number of clusters change. But it doesn’t apply to every data set. As this performance is confined to this dataset. This might be a limitation. When the dataset changes, we cannot guarantee the same variance in the accuracy when we consider such number of clusters. 


## Reference:

•	scikitlearn.org/stable/modules/generated/sklearn.svm.SVC.html

•	https://scikit-learn.org/0.16/modules/generated/sklearn.lda.LDA.html

•	http://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html

•	https://stackoverflow.com/questions/19145332/nltk-counting-frequency-of-bigram





















