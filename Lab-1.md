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

![Valid Password](https://github.com/parasmaharjan/Python_DeepLearning/blob/master/LAB1/screenshot/P1_1.JPG)

**Problem - 2**

`str = input("Enter any string: ")` takes the input from the user. The method **task()** is called from **main()** that performs 3 task of finding the middle word, longest word in sentence and reverse all the word in sentence.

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
Initially the **longest_word** is set to null. Then length of each word in the list is calculated and if the new length is greater than the previous length, assign the word as the longest word. And iterate this process until the end of list.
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

![]()

**Problem - 3**



**Problem - 4**



### Reference
All the style guide is adopted from the PEP-8: https://www.python.org/dev/peps/pep-0008/

The string module is adopted from the python built-in module: https://docs.python.org/3.6/library/string.html
