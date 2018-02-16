# Python and Deep Learning Lab 2
### Author
Paras Maharjan

### Objective
The main objective of this lab is to get familiar with
* data structures. 
* Object Oriented Programming
* [NumPy](http://www.numpy.org/)

### Problem sets

**Problem - 1**

_Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user. _

First we create an empty list `buy_book = []` in which the books within the price range is going to be added. We also need the dictionary of books with its corresponding cost.
```
book_list = {'Python': 50, 'Web': 30, 'C': 20, 'Java': 40, 'Embedded': 200, 'Calculus': 50, 'Statistics': 25}
```

The try-catch loop is used to handle the exceptions. The input is expected to be positive integer. So if the float or string data is provided, the program prompts the user to enter the integer value.
```
    try:
        min_price = int(input("Enter min price: "))
        max_price = int(input("Enter max price: "))
    except ValueError:
        print("Only positive integer value allowed!")
        exit()
```

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P1_1.JPG)

Again if the input price is negative, it prompts user that the price is invalid.
```
    if (min_price < 0) | (max_price < 0) | (max_price < min_price):
        print("Invalid price range")
        exit()
```

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P1_2.JPG)

Finally, the program iterates through all the book in the list to find the book within the price range.
```
# Iterate through the items of dictionary
    for book, price in book_list.items():
        # Check if books in dictionary are in given range
        if price in range(min_price, max_price+1):
            # Append to list of book that can be bought
            buy_book.append(book)
```
If no entry found the program informs the user about non findings else it displays the output within the price range.
```
    if not buy_book:
        print("No book found for price range ", min_price, "-", max_price)
    else:
        print("The list of book that you can buy for price range ", min_price, "-", max_price)
        for i in buy_book:
            print(i)
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P1_3.JPG)




**Problem - 2**

**Problem - 3**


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