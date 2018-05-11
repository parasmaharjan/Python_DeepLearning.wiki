# Deep Learning Lab 3
### Author
Paras Maharjan

### INTRODUCTION

For this lab we are classifying the text into different class using CNN, RNN and LSTM. We will use the DBPedia dataset that contains first paragraph of Wikipedia for nearly half million entries with 14 class labels. For the sake of simplicity we will only work with the small set of dataset (560 data) of all 14 classes that is also provided in the DBPedia dataset.

### OBJECTIVES

* To implement the Text classification with CNN, RNN and LSTM model with the DBPedia dataset which contains 14 classes
* Comparison between different classification

### WORKFLOW

We first define the hyper and training parameters as:

```
tf.flags.DEFINE_integer("embedding_dim", 128, "Dimensionality of character embedding (default: 128)")
tf.flags.DEFINE_string("filter_sizes", "3,4,5", "Comma-separated filter sizes (default: '3,4,5')")
tf.flags.DEFINE_integer("num_filters", 128, "Number of filters per filter size (default: 128)")
tf.flags.DEFINE_float("dropout_keep_prob", 0.5, "Dropout keep probability (default: 0.5)")
tf.flags.DEFINE_float("l2_reg_lambda", 0.0, "L2 regularization lambda (default: 0.0)")

# Training parameters
tf.flags.DEFINE_integer("batch_size", 64, "Batch Size (default: 64)")
tf.flags.DEFINE_integer("num_epochs", 200, "Number of training epochs (default: 200)")
tf.flags.DEFINE_integer("evaluate_every", 100, "Evaluate model on dev set after this many steps (default: 100)")
tf.flags.DEFINE_integer("checkpoint_every", 100, "Save model after this many steps (default: 100)")
tf.flags.DEFINE_integer("num_checkpoints", 3, "Number of checkpoints to store (default: 5)")
# Misc Parameters
tf.flags.DEFINE_boolean("allow_soft_placement", True, "Allow device soft device placement")
tf.flags.DEFINE_boolean("log_device_placement", False, "Log placement of ops on devices")
```

We extract the data from zip file using the data helper module:

```
PATH = 'dbpedia/'

train = pandas.read_csv(PATH + 'train_small.csv', header=None)
#test = pandas.read_csv(PATH + 'test_small.csv', header=None)

x_text = pandas.DataFrame(train.values)[2]
labels = pandas.Series(int(i) for i in train.values[:, 0])
#x_text, y = data_helpers.load_data_and_labels(FLAGS.positive_data_file, FLAGS.negative_data_file)

y = to_categorical(labels)
```

Here the output of y is in one hot format.	

We built the word embedding vector:

```
# Build vocabulary
max_document_length = max([len(x.split(" ")) for x in x_text])
vocab_processor = learn.preprocessing.VocabularyProcessor(max_document_length)
x = np.array(list(vocab_processor.fit_transform(x_text)))
```

We then split the data into train and test data:

```
# Randomly shuffle data
np.random.seed(10)
shuffle_indices = np.random.permutation(np.arange(len(y)))
x_shuffled = x[shuffle_indices]
y_shuffled = y[shuffle_indices]

# Split train/test set
# TODO: This is very crude, should use cross-validation
dev_sample_index = -1 * int(FLAGS.dev_sample_percentage * float(len(y)))
x_train, x_dev = x_shuffled[:dev_sample_index], x_shuffled[dev_sample_index:]
y_train, y_dev = y_shuffled[:dev_sample_index], y_shuffled[dev_sample_index:]
```

For the Recurrent Neural Network with GRU cell the cell in cnn model is defined as:

```
lstm_cell = tf.contrib.rnn.GRUCell(num_units=hidden_unit)
```

For Recurrent Neural Network with LSTM cell the cell in rnn model sssis define as:

```
lstm_cell = tf.nn.rnn_cell.LSTMCell(num_units=hidden_unit)
```

We then use either of these models to train the input data using train_step and then test the model using test_step.

```
def train_step(x_batch, y_batch):
     """   
     A single training step
     """
     feed_dict = {
        cnn.input_x: x_batch,
        cnn.input_y: y_batch,
        cnn.dropout_keep_prob: FLAGS.dropout_keep_prob
     }
     _, step, summaries, loss, accuracy = sess.run(
     train_op, global_step, train_summary_op, cnn.loss, cnn.accuracy],
     feed_dict)
     time_str = datetime.datetime.now().isoformat()
     print("{}: step {}, loss {:g}, acc {:g}".format(time_str, step,
     loss, accuracy))
     train_summary_writer.add_summary(summaries, step)
```

```
def dev_step(x_batch, y_batch, writer=None):
     """
     Evaluates model on a dev set
     """
     feed_dict = {
        cnn.input_x: x_batch,
        cnn.input_y: y_batch,
        cnn.dropout_keep_prob: 1.0
     }
     step, summaries, loss, accuracy = sess.run(
    [global_step, dev_summary_op, cnn.loss, cnn.accuracy],
     feed_dict)
     time_str = datetime.datetime.now().isoformat()
     print("{}: step {}, loss {:g}, acc {:g}".format(time_str, step, 
     loss, accuracy))
     if writer:
          writer.add_summary(summaries, step)
```
 
### EVALUATION AND OUTPUT

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB3/Screenshot/DL_LAB3-cnn_train.JPG)

Figure 1: Accuracy of CNN Text Classification while on 300 steps for train data

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB3/Screenshot/DL_LAB3-cnn_test.JPG)

Figure 2: Accuracy of CNN Text Classification while on 300 steps for unseen data

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB3/Screenshot/DL_LAB3-rnn_train.JPG)

Figure 3: Accuracy of RNN with GRU cell Text Classification

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/DL_LAB3/Screenshot/DL_LAB3-lstm_train.JPG)

Figure 4: Accuracy of LSTM Text Classification

### CONCLUSION

From our observation we found that RNN text classification using GRU cell has better accuracy than CNN and LSTM.