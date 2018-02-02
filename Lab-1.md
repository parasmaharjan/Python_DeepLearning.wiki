# Python and Deep Learning Lab 1
### Author
Paras Maharjan

### Objective
The main objective of this lab is to get familiar with
* basics of python programming language
* conditional statement
* loops
* data structures. 

### Python template

The following template is used throughout the problem for ease of code readability and debugging. 
```
def main():
    #do some task
    module()

def module():
    #do some task

if __name__ == "__main__":
    main()
```

### Python Code

**Problem - 1**

The program starts with the prompt asking for username and password. The **get_username()** and **get_password()** method takes the string as input to username and password.

```
def get_username():
   username = input('Username: ')
   return username 
```

``` 
def get_password(username):
    password = input('Password: ')
    return password 
``` 
The **validate()** method checks if the password is valid or not. The string module is imported `import string` to access method string.**acsii_lowercase**, string.**acsii_uppercase**, string.**digits**, string.**punctuation**.

```
def validate(un, pw):

    # Using the Status flag to maintain the validation of password through
    status = 1

    len(pw)
    # Check if the password length is grater than or equal to 6
    if len(pw) < 6 or len(pw) > 16:
        status = 0
        print('Password length should be in range of 6-16 character')

    # Check if password is equal to username
    if un is pw:
        status = 0
        print('Username and password cannot be same')

    # Check if presence of at least one lower case alphabet
    if len(set(string.ascii_lowercase).intersection(pw)) < 1:
        status = 0
        print("Password need at least one lowercase alphabet a-z")

    # Check if presence of at least one upper case alphabet
    if len(set(string.ascii_uppercase).intersection(pw)) < 1:
        status = 0
        print("Password need at least one uppercase alphabet A-Z")

    # Check if presence of at least one digit
    if len(set(string.digits).intersection(pw)) < 1:
        status = 0
        print("Password must contain at least one digit 0-9")

    # Check if presence of at least one special character [!@$*]
    if not ((len(set(string.punctuation[0]).intersection(pw)) > 0) or\
            (len(set(string.punctuation[3]).intersection(pw)) > 0) or\
            (len(set(string.punctuation[9]).intersection(pw)) > 0) or\
            (len(set(string.punctuation[21]).intersection(pw)) > 0)):
        status = 0
        print("Password must contain at least one special character [ !@$* ]")
    if status is 1:
        print("Password is valid!")
    else:
        print("Password is invalid!")
```
Here I have use the status flag `status = 1`, 1 being valid and 0 being invalid. First the **len()** calculates the length of the password. If the password is less than 6 and greater than 16 the status bit is set to 0 `status = 0` and password is considered as invalid. Similarly, the password is checked for presence of at least one lowercase alphabet, one uppercase alphabet, one digit and one special character [!@$*]. Also if the username and password are same, the password is invalid. If any criteria didn't meet the status flag is set to 0 and also displays the criteria that fails to meet.

![Invalid Password](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P1_2.JPG)

The final output is shown below:

![Valid Password](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P1_1.JPG)

**Problem - 2**

`str = input("Enter any string: ")` takes the input from the user. The method **task()** is called from **main()** that performs task of finding the middle word, longest word in sentence and reverse all the word in sentence.

First the input string is split into list of individual words
```
list = str.split()
```
Then the median of the list is calculated. Since the index of list starts from zero, the median value for list with odd length is given by (length/2)th item and that of even is given by (length/2)-1 and (length/2)th items. 
```
# task 1
length = len(list)
residue = len(list) % 2
if residue > 0:
    print('[', list[int((length) / 2)], ']')
else:
    print('[', list[int(length / 2) - 1], ',', list[int(length / 2)], ']')
```  
Initially the **longest_word** is set to null. Then length of each word in the list is calculated and if the new length is greater than the previous length, the word then assigned as the longest word, and iterate this process until the end of list.
```
# task 2
longest_word = ''
length = 0
for word in list:
    # print(word,',',len(word))
    if len(word) > length:
        length = len(word)
        longest_word = word
print('Longest word: ', longest_word)
```
Finally every word in the list is reversed using `word[::-1]` and later joined to form a sentence. 
```
#task 3
reverse_list = []
for word in list:
    reverse_list.append(word[::-1])
# Join the reversed word to form a sentence
print(' '.join(word for word in reverse_list))
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P2_1.JPG)

The limitation of this program is that if there are two or more longest word with same length, it takes the first occurred word as the longest word.

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P2_2.JPG)

**Problem - 3**

This program takes integers as the input to list and finds the triplets that sum to zero. 

The program first prompts the user to enter the size of list that is to be input, at least 3.
```
# Input the size of the number user want to enter
    length = int(input('Enter the number of list you want as input: '))
```
If the user input number less that 3 the program gets terminated.
```
# Close the program if the input size of list is less than 3
if length < 3:
    print('The size of list must be greater than or equal to 3')
    return
```
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P3_2.JPG)

It then takes the integer as input to list that forms the triplets.
```
# Create empty list
n_list = []
for i in range(1, length+1):
    dummy = int(input('Enter number: '))
    # Create the list by appending the number to the above created list
    n_list.append(dummy)
```
For the sake of easiness unique list of element is prepared ie. no repetition and also ordered in ascending order.
```
# make the unique list of the above number = no repetition
n_set = set(sorted(n_list))
# Sort the list from lower to higher just for ease to the user
number = sorted(n_set)
```
The function **triplet()** then finds all the possible combination of triplet from the list using simple rule of combination.
```
def triplet(n):
    length = len(n)

    # The three loop here iterates through every element of the list to make the 
    #possible triples
    for i in range(0, length):
        for j in range(i+1, length):
            for k in range(j+1, length):
                # Display all the possible triplets
                # print(i+1,',',j+1,',',k+1)

                # Sum the elements
                t_sum = n[i] + n[j] + n[k]

                # Check if the sum is zero
                if t_sum == 0:
                    # Display the triplets that sums to zero
                    print('Triplets sum to zero found: [', n[i], ',', n[j], ',', n[k], ']')
```
The output is shown below:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P3_1.JPG)

**Problem - 4**

The program assumes that the list of students in Python class and Web class is stored in file. 
![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P4_2.JPG)

The separate list of name of students in both the classes is prepared by reading the file. 
```
# Open file of students from Python class
py_file = open('Python_Students.txt','r')
py_students = []
for line in py_file:
    py_students.append(line.strip('\n'))
#print(py_students)

# Open file of students from Python class
web_file = open('Web_Students.txt', 'r')
web_students = []
for line in web_file:
    web_students.append(line.strip('\n'))
#print(web_students)
```
In the method **classify()** the loop iterates through every student in Python class and check if the same student is also in Web class. If true separate list **both** is prepared for the students enrolled in both class else the student is listed in **py_only** or **web_only** list.
```
# This function classifies the students common in both class and students only in Python and only in Web class
def classify(p,w):
    both = []
    py_only = []
    web_only = []
    for name in p:
        if name in w:
            #print('Both: ',name)
            both.append(name)
        else:
            #print('Python: ', name)
            py_only.append(name)
    for name in w:
        if name not in both:
            web_only.append(name)
```

The output is shown below:

![](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P4_1.JPG)


### Reference
All the style guide is adopted from the PEP-8: https://www.python.org/dev/peps/pep-0008/

The string module is adopted from the python built-in module: https://docs.python.org/3.6/library/string.html
