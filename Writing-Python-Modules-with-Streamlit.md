Here you will learn how to write and import custom Python modules with [Streamlit](https://streamlit.io), an open source Python framework that enables the building of web applications with basically little-to-no effort.

# Advantages of Modular Programming
Before beginning the tutorial, let's review the benefits of modular programming.  When developing a software application consisting of various tasks and subtasks it's useful to organise the tasks into modules (a sub-program) and/or packages that are focused on a common domain like a user interface or data storage.  This approach allows a team of developers to work simultaneously on the various components of the software application at a smaller scale rather than on the global scale of the software application.

Furthermore, the splitting of the program into smaller sub-programs improves code readability, reusability and testability.  Since a program module can be enabled as a user-defined function, it provides clarity into what purpose the program module serves. As a separate unit, it can be re-used in other programs reducing redundant code. Errors are easier to diagnose since it can be narrowed down to a function in a particular module, and tested separately from other parts of the software.

# Writing a Python Software Module
The Python Documentation has a very nice tutorial section titled [Modules](https://docs.python.org/3/tutorial/modules.html), which we refer to the reader for an in-depth view into writing a Python module. In this section, we summarise a bit of the information and present some examples.

In Python, a module is a `.py` file containing Python definitions and statements that will get _imported_ into other modules or into the _main_ module (i.e. the program/script that runs at the top-level).  The name of the module (a string) is the value assigned to the global variable `__name__`.  Let's create a Python module right now. Open a text editor and add the following function

```
def say_hello(name):
   print("Hello, {}".format(name))
```
Now save the file as `module_greetings.py`.  Then open a Python Interpreter (e.g. python3.9 or ipython).  At the command prompt, import the module `module_greetings.py` by typing 

```
>>> import module_greetings
```


# Distributed Stonks Project Structure