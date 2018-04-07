# Deep Learning Lab 1
### Author
Paras Maharjan

### Introduction

For this ICP we are using the linear regression model to make prediction in TensorFlow (TF). 

### Objectives

* To get basic knowledge of tensorflow
* Implement linear regression for prediction
* To manipulate the hyper parameter to get better performing results 

### Workflow

_**Problem 1**_

First import the library function numpy, TensorFlow, matplotlib for ploting and xlrd to read Excel file.

```
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf
import xlrd
```

Then we load USA housing data using `xlrd.open_workbook`and save it as numpy array.

```
DATA_FILE = 'USA_Housing.xls'

# Step 1: read in data from the .xls file
book = xlrd.open_workbook(DATA_FILE, encoding_override="utf-8")
sheet = book.sheet_by_index(0)
n_samples = sheet.nrows - 1
data = np.asarray([sheet.row_values(i) for i in range(1, sheet.nrows)])
```

The variable ‘data’ contains the datasets with column entry for: .
* Avg. Area Income
* Avg. Area House Age
* Avg. Area Number of Rooms
* Avg. Area Number of Bedrooms
* Area Population
* Price
* Address

**Tensorflow Node**

We then create tensorflow placeholders and variables that accommodate the size of our datasets. 

```
# Step 2: create placeholders for input X (number of fire) and label Y (number of theft)
X = tf.placeholder(tf.float32, name='Avg_Area_House_Age')
Y = tf.placeholder(tf.float32, name='Price')
Z = tf.placeholder(tf.float32, name='Avg_Area_Number_of_rooms')

# Step 3: create weight and bias, initialized to 0
w1 = tf.Variable(0.0, name='weights1')
b1 = tf.Variable(0.0, name='bias1')
w2 = tf.Variable(0.0, name='weights2')
b2 = tf.Variable(0.0, name='bias2')

# Step 4: build model to predict Y
Y_predicted1 = X * w1 + b1
Y_predicted2 = Z * w2 + b2
```

**Linear Regression**

Linear Regression is a predictive analysis. We used the simple linear regression model to estimate data.

```
# Step 4: build model to predict Y
Y_predicted1 = X * w1 + b1
Y_predicted2 = Z * w2 + b2
```

**Loss function**

This loss function help to give feedback to the tensorflow to minimize the error in next iteration by updating the value of weight and bais.

```
# Step 5: use the square error as the loss function
loss1 = tf.square(Y - Y_predicted1, name='loss1')
loss2 = tf.square(Y - Y_predicted2, name='loss2')
```

**Optimizer**

We used the gradient decent optimizer to minimize the cost ie. update the value of w and b to minimize loss. TF function GradientDescentOptimizer uses the gradient decent to update these values.

```
# Step 6: using gradient descent with learning rate of 0.01 to minimize loss
optimizer1 = tf.train.GradientDescentOptimizer(learning_rate=0.0001).minimize(loss1)
optimizer2 = tf.train.GradientDescentOptimizer(learning_rate=0.0001).minimize(loss2)
```

**Session**

We iterate through each batch while updating the weight and bias that minimizes the error.

```
with tf.Session() as sess1:
    # Step 7: initialize the necessary variables, in this case, w and b
    sess1.run(tf.global_variables_initializer())

    writer1 = tf.summary.FileWriter('./graphs/linear_reg', sess1.graph)

    # Step 8: train the model
    for i in range(2):  # train the model 50 epochs
        total_loss = 0
        for _, x, _, _, _, y,_ in data:
            # print(x,y)
            # Session runs train_op and fetch values of loss
            _, l = sess1.run([optimizer1, loss1], feed_dict={X: x, Y: y})
            total_loss += l
        print('Epoch {0}: {1}'.format(i, total_loss / n_samples))
    # close the writer when you're done using it
    writer1.close()

    # Step 9: output the values of w and b
    w1, b1 = sess1.run([w1, b1])
```

Finally we plot the predicted line that fit our dataset.

**Output**

The final output of the program is shown in the figure below:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP2/Screenshot/Problem1a.png)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP2/Screenshot/Problem1b.png)

_**Problem 2**_

For problem 2 we are using Smoking dataset that contains multiple columns as inputs and label.

The model is linear regression build as:

```
# Step 4: build model to predict Y
Y_predicted = X1 * w1 + X2 * w2 + b
```

In TF session for training we use two input to predict output.

```
# Step 8: train the model
    for i in range(2):  # train the model 50 epochs
        total_loss = 0
        for x1, x2, y, _ in data:
            # Session runs train_op and fetch values of loss
            _, l = sess.run([optimizer, loss], feed_dict={X1: x1, X2: x2, Y: y})
            total_loss += l
```

### Tensorboard Graph

**Graph for Problem 1**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP2/ICP2-2a-graph.png)

**Graph for Problem 2**

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_ICP2/ICP2-2b-graph.png)

### Conclusion

Since we are using simple linear regression model and simple loss function the accuracy is not very good. It is found that the output for multiple input variable has better performance. Also greater the itteration and slower the gradient decent step better the results.
