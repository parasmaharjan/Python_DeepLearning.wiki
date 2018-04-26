# Deep Learning Lab 1
### Author
Paras Maharjan

### INTRODUCTION

For this lab we are classifying the text into different class using CNN. We will use the DBPedia dataset that contains first paragraph of Wikipedia for nearly half million entries with 14 class labels. For the sake of simplicity we will only work with the small set of dataset (560 data) of all 14 classes that is also provided in the DBPedia dataset.

### OBJECTIVES

* To implement the Text classification with CNN model with the DBPedia dataset which contains 14 classes
* Show the graph in tensor board
* Change the hyper parameters to get different output

### WORKFLOW

First we import the modules in python for numpy, pandas and tensorflow.

```
import numpy as np
import pandas
import tensorflow as tf
```

Some important parameters define:
```
FLAGS = None
PATH = 'dbpedia_data/dbpedia_csv/'

MAX_DOCUMENT_LENGTH = 100
EMBEDDING_SIZE = 20
N_FILTERS = 10
WINDOW_SIZE = 20
FILTER_SHAPE1 = [WINDOW_SIZE, EMBEDDING_SIZE]
FILTER_SHAPE2 = [WINDOW_SIZE, N_FILTERS]
POOLING_WINDOW = 4
POOLING_STRIDE = 2
n_words = 0
MAX_LABEL = 15
WORDS_FEATURE = 'words'  # Name of the input words feature.
```

The main program starts by downloading the DBPedia datasets and giving it as the input for training data and testing data.
```
train = pandas.read_csv(PATH + 'train_small.csv', header = None)
test = pandas.read_csv(PATH + 'test_small.csv', header = None)

x_train = pandas.DataFrame(train.values)[2]
y_train = pandas.Series(int(i) for i in train.values[:,0])
x_test = pandas.DataFrame(test.values)[2]
y_test = pandas.Series(int(i) for i in test.values[:,0])
```

Then we use the TensorFlow vocabulary processor to index the words in the dataset. Vocabulary processor will also the process and formats the indexed word before feeding to the CNN layer. It will set the maximum length of data input to 100 either by truncating or appending nulls in the input data.
```
vocab_processor = tf.contrib.learn.preprocessing.VocabularyProcessor(MAX_DOCUMENT_LENGTH)
x_train = np.array(list(vocab_processor.fit_transform(x_train)))
x_test = np.array(list(vocab_processor.transform(x_test)))
n_words = len(vocab_processor.vocabulary_)
print('Total words: %d' % n_words)
```

The output of the indexed word is then feed to the TensorFlow estimator that uses our cnn_model.
```
classifier = tf.estimator.Estimator(model_fn=cnn_model)
```

The CNN model uses two layer convolution layers that will improve the overall accuracy of the system.
```
def cnn_model(features, labels, mode):
  word_vectors = tf.contrib.layers.embed_sequence(
      features[WORDS_FEATURE],vocab_size=n_words, embed_dim=EMBEDDING_SIZE)
  word_vectors = tf.expand_dims(word_vectors, 3)
  with tf.variable_scope('CNN_Layer1'):
    # Apply Convolution filtering on input sequence.
    conv1 = tf.layers.conv2d(
        word_vectors,
        filters=N_FILTERS,
        kernel_size=FILTER_SHAPE1,
        padding='VALID',
        # Add a ReLU for non linearity.
        activation=tf.nn.relu)
    # Max pooling across output of Convolution+Relu.
    pool1 = tf.layers.max_pooling2d(
        conv1,
        pool_size=POOLING_WINDOW,
        strides=POOLING_STRIDE,
        padding='SAME')
    # Transpose matrix so that n_filters from convolution becomes width.
    pool1 = tf.transpose(pool1, [0, 1, 3, 2])
  with tf.variable_scope('CNN_Layer2'):
    # Second level of convolution filtering.
    conv2 = tf.layers.conv2d(
        pool1,
        filters=N_FILTERS,
        kernel_size=FILTER_SHAPE2,
        padding='VALID')
    # Max across each filter to get useful features for classification.
    pool2 = tf.squeeze(tf.reduce_max(conv2, 1), squeeze_dims=[1])

  # Apply regular WX + B and classification.
  logits = tf.layers.dense(pool2, MAX_LABEL, activation=None)

  predicted_classes = tf.argmax(logits, 1)
  if mode == tf.estimator.ModeKeys.PREDICT:
    return tf.estimator.EstimatorSpec(
        mode=mode,
        predictions={
            'class': predicted_classes,
            'prob': tf.nn.softmax(logits)
         })

  loss = tf.losses.sparse_softmax_cross_entropy(labels=labels, logits=logits)
  if mode == tf.estimator.ModeKeys.TRAIN:
    optimizer = tf.train.AdamOptimizer(learning_rate=0.01)
    train_op = optimizer.minimize(loss, global_step=tf.train.get_global_step())
    return tf.estimator.EstimatorSpec(mode, loss=loss, train_op=train_op)

  eval_metric_ops = {
      'accuracy': tf.metrics.accuracy(
          labels=labels, predictions=predicted_classes)
  }
  return tf.estimator.EstimatorSpec(
      mode=mode, loss=loss, eval_metric_ops=eval_metric_ops)
```

After creating the model, we train the model with the training data. We set the shuffle flag so that for every run of the program the input data will change the order hence changing the index of word and word embedding matrix and finally affecting the accuracy of the network.
```
train_input_fn = tf.estimator.inputs.numpy_input_fn(
x={WORDS_FEATURE: x_train},
      y=y_train,
      batch_size=len(x_train),
      num_epochs=None,
      shuffle=True)

classifier.train(input_fn=train_input_fn, steps=100)
```

Finally we evaluate the model using test data.
```
test_input_fn = tf.estimator.inputs.numpy_input_fn(
x={WORDS_FEATURE: x_test},
y=y_test,
num_epochs=1,
shuffle=False)

scores = classifier.evaluate(input_fn=test_input_fn)
print('Accuracy: {0:f}'.format(scores['accuracy']))
```

### EVALUATION AND OUTPUT

The accuracy of the CNN for the unseen test data was found to be 47.1429 % which is satisfactory since the input data was only of size 560 samples for 14 class labels.

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB2/screenshot/Accuracy.JPG)

### CONCLUSION

In this lab we were able to perform text classification using 2 layers CNN. Even though the output was found to be only 47.14%, we can improve the network performance by input large corpus provided by the DBPedia. 
