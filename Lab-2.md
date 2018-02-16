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

_Consider a shop UMKC with dictionary of all book items with their prices. Write a program to find the books from the dictionary in the range given by user._

First we create an empty list `buy_book = []` in which the books within the price range is going to be added. We also need the dictionary of books with its corresponding cost.
```
book_list = {'Python': 50, 'Web': 30, 'C': 20, 'Java': 40, \
             'Embedded': 200, 'Calculus': 50, 'Statistics': 25}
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
If no entry found the program informs the user about not finding any book else it displays the output within the price range.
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

_With any given number n,  In any mobile , there is contact list. Create a list of contacts and then prompt the user to do the following: 
a)Display contact by name 
b)Display contact by number 
c)Edit contact by name 
d)Exit 
Based on the above scenario, write a single program to perform the above the operations.Each time an operation is performed on the list, the contact list should be displayed._

We first create a class of `Contact` and create the constructor to initialize the data members of each instances ``
```
class Contact:
    def __init__(self, name, number, email):
        self.name = name
        self.number = number
        self.email = email
        contact_list.append([self, self.name, self.number])
```
```
contact_1 = Contact('Paras', '9849xxxxxx', 'paras.maharjan@gmail.com')
    contact_2 = Contact('Sushma', '9860xxxxxx', 'sushma.maharjan@gmail.com')
    contact_3 = Contact('Sarap', '9861xxxxxx', 'sarap.maharjan@gmail.com')
```

The program then prompts the user to enter the option:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P2_1.JPG)

If the user enter zero '0' it displays all the contact list.
```
for contact in contact_list:
    print(contact[0].display_name(), '\t', contact[0].display_number(), '\t', contact[0].display_email())
```

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P2_2.JPG) 

if the user enter one '1' the program do search by name.
```
def display_by_name(search_name):
    for contact in contact_list:
        # print(contact)
        if contact[1] == search_name:
            print('')
            print('Name: ', contact[0].display_name())
            print('Number: ', contact[0].display_number())
            print('Email: ', contact[0].display_email())
            break
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P2_3.JPG) 

Similarly for input of two '2' the program do search by number.
```
def display_by_number(search_number):
    for contact in contact_list:
        # print(contact)
        if contact[2] == search_number:
            print('')
            print('Name: ', contact[0].display_name())
            print('Number: ', contact[0].display_number())
            print('Email: ', contact[0].display_email())
            break
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P2_4.JPG)

Finally for the option 3 the user can edit the contact. If the name and number is already exist the program informs the user about the issue.
```
for contact in contact_list:
    if (new_name in contact) | (new_number in contact):
        print('')
        print("Name or Number already exist")
        break
```

Else the list is updated and the whole contact list is displayed again.
```
for idx, contact in enumerate(contact_list):
    if contact[1] == old_name:
        contact[0].update(new_name, new_number, new_email)
        contact_list[idx][1] = new_name
        contact_list[idx][2] = new_number
display_all()
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P2_5.JPG)


**Problem - 3**

_Airline Booking Reservation System_

I have created five class `Person`, `Payment`, `Passenger`, `Employee` and `Flight`. Each class has its own constructor to initialize the value to the instances. 

Here the class `Passenger` and `Employee` inherits the class `Person` and `Payment`. So, ever public member of super class is inherited to these classes. And the class `Flight` inherits the class `Passenger`.
```
class Passenger(Person, Payment):
    ...
class Flight(Passenger):
    ...
class Employee(Person, Payment):
    ...
```

Class `Employee` has a private data member `self.__bonus = 0` that can only be accessed within that class.

The first part of program creates the instances and uses the its method to get the value from class.
```
employee_info.append(Employee("Paras", '9849654321', 0, 1000, 0))
employee_info.append(Employee("Sarap", '9849567890', 1, 2000, 1))

flight_list.append(Flight('Sushma', '9860123456', 0, 300, 0, 'BOING123', 'Kathmandu', 'Kansas City'))
flight_list.append(Flight('Amhsus', '9818987654', 1, 500, 1, 'BOING567', 'Kathmandu', 'Paris'))

person = Person('Smith', '9847888999')
print(person.get_person_info())

payment = Payment(1, 100)
print(payment.get_payment_info())

passenger = Passenger('John', '9803012012', 0, 500, 1)
print(passenger.get_person_info())
print(passenger.get_payment_info())
print(passenger.get_passenger_info())
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_0.JPG)

The user is then prompt to select different option to get, search and update the list.

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_1.JPG)

The final outputs are shown below:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_2.JPG)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_3.JPG)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_4.JPG)

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB2/screenshot/P3_5.JPG)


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