# *Python*

Python is one of the simple programming language. It is used for ***web development***, ***software development***, ***Complex mathematics*** and so on. Python works different operating system like: - MAC, Linux, Windows etc. It is a lot similar to English language and simpler than other languages. We need fewer number of lines compared to other languages. And the best thing about python that it is an object-oriented programing language like java. Python runs on an interpreter system (*Interpreter system means code is executed as soon as it is written. So, prototyping is quick*). There are 4 major field that I would like to discuss about python. These are: -
   1. **Syntax and Semantics**
   2. **Data Structures and Libraries**
   3. **Supported Paradigms**
   4. **Under the Hood**


***

### 1) Syntax and Semantics:
The code of any languages is similar with other language. But the most unique that it doesn't need a "*;*" Semi-Colon at the end of the command. Python uses new lines to complete a command. For example;

> `print ("Hello World!")`

And it's going to print **Hello World!**.

* **Indentation**

In other codes indentation doesn't effect the program. But in python it is really important. Because python doesn't need curly brackets `{--}` to define functions or loops. So, it relies on *indentation* and *whitespaces*. For example;

This code works. :+1:
:thumbsup::100:
```
 if a>10
     print("That's weird")
 else
     print("Seriously!!")
```

But this code doesn't work because of not using the indentation correctly. :-1:
:thumbsdown::sweat:
```
 if a>10
 print("That's weird")
 else
 print("Seriously!!")
```

* **Variables**

In python, variables are not declared. It is declared as we assign a value to it. Normally, in other language we have to mention a datatype (`int, double` etc) for creating a variable. But in python we don't have to mention a datatype. For Example: 

`a=10`

`x="That's a relief"`

A variable can be given any name by following some conditions that are given below: 
- [ ] Variable start with a letter, cannot start with a number.
- [ ] Variable can only contain alpha-numeric characters (A-Z) and underscore ( _ ).
- [ ] Variables in Python are case sensitive.



***


### 2) Data Structures and Libraries:

* **Datatypes**

Python has a lot of datatypes. We are going to discuss a couple of them over here.

*List:* It is a built-in datatype that is used to store a collections of data. The List item are indexed that start from 0 like: `List[0]`, `List[1]` and so on. Example: -
```
thislist = ["apple", "banana", "cherry"]
print(thislist)
```

*Dictionaries:* It is also a built-in datatypes that is used store value in key: value pairs. The value can also be referred by using the key name. Example: -
```
thisdict = {
  "brand": "Ford",
  "model": "Mustang",
  "year": 1964
}
print(thisdict)
``` 

*Tuple:* This is also a built-in-datatypes that is also used to store a collections of data. This is also indexed like `List`. Example: -
```
thistuple = ("Jahid", "Mazed", "Arafat", "Mahmud")
print(thistuple)
```

A comparison between **List** and **Dictionaries** and **Tuple** are given below:
     *List*       |  *Dictionaries*   |  *Tuple* 
----------------  | ---------------   | ----------------
Collection of data is ordered using index | Collection of data stored in value pairs   | Collection of data is ordered using index    
It is changeable                          | It is changeable                           | It is unchangeable 
Creating duplicate members is possible    | Creating duplicate member is not possible. | Creating duplicate members is possible 


* **Libraries**
Almost all of the programming language contains libraries that are used in code. A library is simply a collection of core modules. It contains the modules that are written in python or C. Here, we are going to provide a few information about **Matplotib** whic is library in python.
*Matplotib:* This is a graph plotting library in python that serves as a visualization utility. To import matplotib we just write `import matplotib`. Below I have given a image as an example: 

![Python_MatPlotib](https://www.askpython.com/wp-content/uploads/2020/02/Python-Matplotlib-1024x683.png)


***

### 3) Supported paradigms: 
Python support the four main programming paradigm.
* **Functional**

Function is a block of codes that is executed when it is called. It works almost like java. It can take parameters of data and return result of data. When a create function and you want to use it in a class than you have to import it into the class like these:
 `from function import *`. Example of making a function: -
```
def my_function():
  print("Hello from a function")

my_function()
```
 
* **Object-Oriented**

Python is also a *Object-Oriented* programming language like java. So, it is a bit complex but it also have a lot of advantages. It support *Inheritance*, that means you can reuse the code. Also *Polymorphism* is usable which increase the flexibility. One can do effective problem solving using OOP python.    

* **Procedural**

Python is also a *Procedural programming paradigm* which means it performs series of modules that are grouped in functions. So, the code is serially executed. 

* **Imperative**

Python supports *Imperative programing*. It is a paradigm where the program describe the steps that change the state of the computer. So, it technically tells the computer how to accomplish it.

 
***


### 4) Under the Hood:

Python is a lot simpler language than other languages and it is also an Object-Oriented Language. So, it is easy to do complex programming using this language. Even **Google Assistant** is being created using Python. That tells us how effective python is. Python is a *Interpreted language*that means python is directly converted into bytecode than it is executed by python virtual machine. And the Interpreter is used to convert the High-Level Language into machine code. Python manages the memory as **Blocks** which means chunks of memory. The object fills the memory and if it's destroyed the manager fills the space with same size of new object. But you can't know the length of the value stored in the memory address that is accessing so, python cannot access the memory directly.


 
