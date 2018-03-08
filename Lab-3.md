# Python and Deep Learning Lab 3
### Author
Paras Maharjan

### Objective
The main objective of this lab is to get familiar with
* Prediction using Linear Discriminant Analysis
* Implementation of Support Vector Machine
* Text summarization using nltk
* Accuracy of KNN for different values of K

### Problem sets

**Problem – 1**

For this problem we first load the fisheriris data from sklearn dataset. 
```
from sklearn import datasets
iris = datasets.load_iris()
X = iris.data
y = iris.target
target_names = iris.target_names
```

We are using LDA from sklearn to make prediction for new data. So we need to build the LDA model and train the model with available training data.
```
lda = LinearDiscriminantAnalysis(n_components=3)
predict = lda.fit(X, y).transform(X)
```

To predict we can use the predict() module from LDA model trained with training data.
```
print("New predict for [6.0, 2.5, 7.0, 2.4]: ", target_names[lda.predict([[6.0, 2.5, 7.0, 2.4]])])
```

Finally we also draw the plot to visualize the classification performed by the LDA.
```
plt.figure()
colors = ['navy', 'turquoise', 'darkorange']
for color, i, target_name in zip(colors, [0, 1, 2], target_names):
        plt.scatter(predict[y == i, 0], predict[y == i, 1], alpha=.8,
                    color=color, label=target_name)
plt.legend(loc='best', shadow=False, scatterpoints=1)
plt.title('LDA of IRIS dataset')
plt.show()
```
 
**Output:**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P1_2.JPG)
 
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P1_1.png)

Logistic Regression is a classification algorithm traditionally limited to only two class classification problems. If you have more than two classes then the Linear Discriminant Analysis algorithm is the preferred linear classification technique. Similarly Logistic Regression is based on maximum likelihood estimation while Linear Discriminant Analysis is based on least square estimation. 

**Problem – 2**

For this Problem we first load the iris data from sklearn datasets.
```
from sklearn.datasets import load_iris

iris = load_iris()
```

Then we split the data into training set and testing set. Usually cross validation scheme uses 70% training data and 30% testing data. 
```
from sklearn.model_selection import train_test_split

x_train, x_test, y_train, y_test = train_test_split(iris.data, iris.target, test_size=0.3)
```

Then we used the scikit learn inbuilt function to perform SVM classification. By default the Support Vector Classification module in sklearn uses the RBF as its kernel. To use the linear kernel we have to specify it in the argument.
```
from sklearn import svm

rbf = svm.SVC()
linear = svm.SVC(kernel='linear')
```

After building a model we have to train the model. We use the sklearn fit() module with the parameter training data and training label.
```
rbf.fit(x_train, y_train)
linear.fit(x_train, y_train)
```

Now we can test our test data by using predict() module with argument test data.
```
rbf_labels = rbf.predict(x_test)
linear_labels = linear.predict(x_test)
```

The output of predict is the predicted labels. The error is calculated by summing the miss classified data.
```
print("RBF Error:",(y_test != rbf_labels).sum()/y_test.__len__())
print("Linear Error:",y_test != linear_labels).sum()/ y_test.__len__())
```

We also displayed the confusion matrix and the classification report using sklearn metrics.
```
from sklearn import metrics
print(metrics.confusion_matrix(y_test, rbf_labels))
print(metrics.classification_report(y_test, linear_labels))
```
 
**Output:**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P2_1.JPG)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P2_2.JPG)

The accuracy of RBF is higher than linear kernel of SVM. This is because RBF makes the best fitting curve trying to enclose almost all training points hence making efficient decision boundary than linear boundary that of linear kernel. Also we can further improve the accuracy of RBF by changing the value of the parameter ’gamma’ and box constrain ‘C’ . However if the data is linear linear kernel outperforms the RBF kernel.

**Problem – 3**

For this problem we need to summarize the text using NLTK. The text I took was zen of Python. One of the many ester egg of Python is Zen of Python: `import this`

We first save this text to file. So to read the content of file we opened the file and loop through the file to gets all of its contents.
```
with open("Text.txt", 'r') as file:
        content = file.read()
```

Then we find the tokens related to the contents of file.
```
import nltk

tokens = nltk.word_tokenize(content)
```

Then we lemmatized the tokens and formed the Bi-gram of lemmatize words.
```
from nltk.stem import WordNetLemmatizer

lemmatizer = WordNetLemmatizer()
lemmatize_word = []
for words in tokens:
        lemmatize_word.append(lemmatizer.lemmatize(words))
bi_word = []
for w1, w2 in nltk.bigrams(lemmatize_word):
        bi_word.append([w1, w2])
```

Now we find the repeated bigram in the text and find the top five bigram.
```
from collections import Counter
from operator import itemgetter

bi_word_counter = Counter(tuple(r) for r in bi_word)
top_bi_gram = list(sorted(bi_word_counter.items(),key=itemgetter(1), reverse=True)[:5])
top_bi_gram_ = []
for i in range(0, len(top_bi_gram)):
        top_bi_gram_.append(top_bi_gram[i][0])
```

Finally we iterate through the sentence once again to find the associated top bigram.
```
for sent in sentences:
        tokens = nltk.word_tokenize(sent)
        lemmatize_word = []
        for words in tokens:
                lemmatize_word.append(lemmatizer.lemmatize(words))
        for w1, w2 in nltk.bigrams(lemmatize_word):
                if (w1, w2) in top_bi_gram_:
                       print(sent)
                       break 
```
 
**Output:**
 
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P3_1.JPG)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P3_2.JPG)

**Problem – 4**
```
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.colors import ListedColormap
from sklearn import neighbors, datasets

# import iris data
iris = datasets.load_iris()

# taking the first 2 features.
X = iris.data[:, :2]
y = iris.target

h = .02

# Create color maps
cmap_light = ListedColormap(['#FFAAAA', '#AAFFAA', '#AAAAFF'])
cmap_bold = ListedColormap(['#FF0000', '#00FF00', '#0000FF'])

for n_neighbors in [5, 50]:
    # Build KNN classifier
    knn = neighbors.KNeighborsClassifier(n_neighbors)
    knn.fit(X, y)

    # Plot the decision boundary
    # meshgrid create
    x_min, x_max = X[:, 0].min() - 1, X[:, 0].max() + 1
    y_min, y_max = X[:, 1].min() - 1, X[:, 1].max() + 1
    xx, yy = np.meshgrid(np.arange(x_min, x_max, h),
                         np.arange(y_min, y_max, h))
    Z = knn.predict(np.c_[xx.ravel(), yy.ravel()])

    # Put the result into a color plot
    Z = Z.reshape(xx.shape)
    plt.figure()
    plt.pcolormesh(xx, yy, Z, cmap=cmap_light)

    # Plot also the training points
    plt.scatter(X[:, 0], X[:, 1], c=y, cmap=cmap_bold,
                edgecolor='k', s=20)
    plt.xlim(xx.min(), xx.max())
    plt.ylim(yy.min(), yy.max())
    plt.title("3-Class classification (k = %i)"% (n_neighbors))

plt.show()
```

**Output:**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P4_1.png)
 	 
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB3/screenshot/P4_2.png)

The above program computes the K-Nearest Neighbor for K = 5 and 50. The plot shown above clearly displays that for lesser value of K, though it tries to accommodate every possible data to the respective class the classification is not properly distributed and is can see the effect of noise. While for higher value of K, the distribution is lot uniform and there is less noise from data.   

**Reference**

All the style guide is adopted from the PEP-8: [https://www.python.org/dev/peps/pep-0008/](https://www.python.org/dev/peps/pep-0008/)

Install scikit learn:  [http://scikit-learn.org/stable/install.html](http://scikit-learn.org/stable/install.html)

Fisher iris dataset: [http://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html](http://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html)

