# Deep Learning Lab 1
### Author
Paras Maharjan

### Introduction

For this LAB we are using the logistic regression model to classify MNIST dataset in TensorFlow (TF). TF is an open source library for machine learning model using graph. 

### Objectives

* To get basic knowledge of tensorflow
* Implement logistic regression to classify the dataset
* To manipulate the hyper parameter to get better performing results 

### Workflow

First import the library function TensorFlow.

```
import tensorflow as tf
# Import MNIST data
from tensorflow.examples.tutorials.mnist import dataset
```

Then we download and save data for future use in temporary folder. 

```
# Download the data from internet and save it for future use
mnist = dataset.read_data_sets("/tmp/data/", one_hot=True)
```

The variable ‘mnist’ contains the training and testing datasets with its respective label.

**Tensorflow Node**

We then create tensorflow placeholders and variables that accommodate the size of our datasets. 

```
# Tensorflow Graph Input
# mnist handwritten digit image is of shape 28*28=784
x = tf.placeholder(tf.float32, [None, 784])
# from digit 0-9 = 10 digits as output 
y = tf.placeholder(tf.float32, [None, 10])

# Set model weights
w = tf.Variable(tf.zeros([784, 10]))
b = tf.Variable(tf.zeros([10]))
```

**Logistic Regression**

Logistic Regression is a predictive analysis. We used the simple logistic regression model to classify our data.

```
# Construct simple logistic regression model
# y = m.x+c
predicted_output = tf.matmul(x, w) + b 
```

**Loss function**

This loss function help to give feedback to the tensorflow to minimize the error in next iteration by updating the value of weight and bais.

```
# Minimize error using oss function
cost = tf.reduce_mean(tf.square(y-predicted_output))
```

**Optimizer**

We used the gradient decent optimizer to minimize the cost ie. update the value of w and b to minimize loss. TF function GradientDescentOptimizer uses the gradient decent to update these values.

```
# Gradient Descent optimizer from tf library
# with cost minimization
optimizer = tf.train.GradientDescentOptimizer(learning_rate).minimize(cost)
```

**Session**

We then initialize all the variable to default value and run the session

```
# Initialize the variables to default values
init = tf.global_variables_initializer()

# Start training session
with tf.Session() as sess:

    # Running the initializer
    sess.run(init)

    # Initialize write to graph
    writer = tf.summary.FileWriter('./graphs/logistic_reg', sess.graph)
    
    # Train the model iteratively
    for epoch in range(epochs):
        avg_cost = 0.
        total_batch = int(mnist.train.num_examples/batch_size)
        # Loop over all batches
```

We iterate through each batch while updating the weight and bias that minimizes the error.

```
for i in range(total_batch):
         batch_xs, batch_ys = mnist.train.next_batch(batch_size)
         # Running optimization and cost will give loss value
         _, loss = sess.run([optimizer, cost], feed_dict={x: batch_xs,
                                                          y: batch_ys})
         # Compute average loss
         avg_cost += loss / total_batch
    # Display logs per epoch step
    print("Epoch:",'%d'%(epoch+1),"cost=", "{:.5f}".format(avg_cost))
```

Finally we test out predicted output with the original output label and calculate the accuracy.

```
writer.close()

# Test model
correct_pred=tf.equal(tf.argmax(predicted_output, 1), tf.argmax(y, 1))
# Calculate accuracy
accuracy = tf.reduce_mean(tf.cast(correct_pred, tf.float32))
print("Accuracy:", accuracy.eval({x: mnist.test.images,
                                  y:mnist.test.labels}))
```

**Datasets**

We used the Mixed National Institute of Standards and Technology (MNIST) database which contains images of handwritten digits. Each image is 28x28 pixels, and is reshaped to 1D array of size 1x786. The digits ‘0’, ‘1’, …., ‘9’ are labeled 0-9 respectively.

 ![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/Mnist.JPG)

**Parameters**

We difined the hyper parameters learning rate, batch size and number of iteration (epochs) as follows:

```
# Tensor flow hyper parameters
# Change this to get better results
learning_rate = 0.01
epochs = 25
batch_size = 100
```

By tuning these parameters we can increase the accuracy and decrease the training period.

### Evaluation and Output

The final output of the program is shown in the figure below for different parameters set. The accuracy was found to be about 86% in both cases. 

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/Output-1.JPG)
 
Figure 1: For Epochs = 50 and learnign rate = 0.025	 


![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/Output-2.JPG)

Figure 2: For Epochs = 10 and learnign rate = 0.01


**Graph**

We used the tensor board to visualize the graph of tensorflow. The graph show the flow of tensor, node operations, input and output and many more status.

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/Tensorboard.png) 

Figure 3: Command line for tensorboard graph


![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/LAB1-MainGraph.JPG)


![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB1/screenshot/LAB1-AuxilaryNodes.JPG)

### Conclusion

Since we are using simple logistic regression model and simple loss function the accuracy is not very good. It is found that using the inbuilt logistic regression model like softmax model and entropy function as loss function the system performs better than the current version.
