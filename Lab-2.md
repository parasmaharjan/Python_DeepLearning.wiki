# Python and Deep Learning Lab 2
### Author
Paras Maharjan

### Objective
The main objective of this lab is to get familiar with
* data structures. 
* Object Oriented Programming
* [NumPy](http://www.numpy.org/)

### Problem sets



**Problem - 4**

_Using Numpy create random vector of size 15 having only Integers in the range 0 -20. Write a program to find the most frequent item/value in the vector list._

NumPy is the package in Python for scientific computation. NumPy provides python the functionality such as N dimensional array, linear algebra, Fourier transform and many more. 

For solving the Problem 4 we first need to [install NumPy using pip](https://scipy.org/install.html). On your windows terminal or the pycharm terminal type `pip install numpy` to install numpy.

We can then import numpy module in python as:
```
import numpy as np
```

Now we create a numpy array of random integer as:
```
random_integer = np.random.randint(20, size=15)
```

`random.randint()` takes two argument. First is the range and the second is the size. The output is the ndarray of size 15 from range 0 to 20. First line in figure below shows the generated random integer.

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P4_1.JPG)

The random integer generated is repetitive, so to count the number of repetition we first make a unique entries of integer and its respective number of repetition. The NumPy module `numpy.unique()` does this with the input `ndarray` and the parameter `return_counts` set to `True`
```
unique_data, repetition = np.unique(random_integer, return_counts=True)
``` 

Then we create a dictionary of `unique_data` and `repetition` using `dict()`. `zip()` is used for array comprehension ie. paring the two for more array
```
dict_integer = dict(zip(unique_data, repetition))
```

Finally we loop through the items of dictionary to find the item with maximum value of repetition.
```
for k, v in dict_integer.items():
    # Check if the value of each item is equal to the max value of the dictionary
    if v == max(dict_integer.values()):
        # Print the max key value pair
        print('max value: ', k, ':',v)
```

The final output is as shown in figure below:
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P4_2.JPG)


### Reference
All the style guide is adopted from the PEP-8: https://www.python.org/dev/peps/pep-0008/

All the reference for data structures used in this Lab-2 can be found in https://docs.python.org/3/tutorial/datastructures.html

Install NumPy: https://scipy.org/install.html