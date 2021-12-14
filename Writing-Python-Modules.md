# Advantages of Modular Programming
When developing a software application consisting of various tasks and subtasks it's useful to organise the tasks into modules (a sub-program) and/or packages that are focused on a common domain like a user interface or data storage.  This approach allows a team of developers to work simultaneously on the various components of the software application at a smaller scale rather than on the global scale of the software application.

Furthermore, the splitting of the program into smaller sub-programs improves code readability, reusability and testability.  Since a program module can be enabled as a user-defined function, it provides clarity into what purpose the program module serves. As a separate unit, it can be re-used in other programs reducing redundant code. Errors are easier to diagnose since it can be narrowed down to a function in a particular module, and tested separately from other parts of the software.

# Writing a Python Software Module
The Python Documentation has a very nice tutorial section titled [Modules](https://docs.python.org/3/tutorial/modules.html), which we refer to the reader for an in-depth view into writing a Python module. In this section, we summarise a bit of the information and present some examples.

In Python, a module is a `.py` file containing Python definitions and statements that will get _imported_ into other modules or into the _main_ module (i.e. the program/script that runs at the top-level).  The name of the module (a string) is the value assigned to the global variable `__name__`.  Let's create a Python module right now. Open a text editor and add the following function that accepts a string argument `name` and will called with return a greeting "Hello, {name}" 

```
def say_hello(name):
   print("Hello, {}".format(name))
```
Now save the file as `module_greetings.py`. And voila, there is your python module.  You can add more content to a python module such as variables, functions, and classes.  Again the idea is that module is a subprogram for performing a specific task of the application.  In the next section, we see how to import a module.

# Importing a Python Module

For the first example of importing a python module, let's open a Python Interpreter (e.g. python3.9 or ipython) to run an interactive Python session.  At the command prompt, import the module `module_greetings.py` by typing 

```
>>> import module_greetings
```
We now want to call the function `say_hello` in the module and provide it an string argument `"Carl"` in place of name.  If you type `say_hello("Carl")` you will get the error called `NameError` shown below

```
>>> say_hello("Carl")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'say_hello' is not defined
```
This type of error is raised when an invalid variable or function name is called.  Perhaps, you're wondering, "_we just defined `say_hello` in our module which we imported into this Python session. Why didn't the Python interpreter find it?_" The short answer is that it's because the interpreter did not import the function inside the module with the `import module_greetings` command.  The long answer is that as a result it did not find it in the global [namespace](https://betterprogramming.pub/namespacing-with-python-79574d125564) of the Python interpreter; the function lives in the Module global namespace. Therefore, to call the functions or variables inside the module after importing it one must include the module name as a prefix followed by a `.` and then the name of the function, variable or class (e.g. `module_name.name_of_function`). Using this syntax, we see now that we can call the function `say_hello`

```
>>> module_greetings.say_hello("Carl")
Hello Carl
``` 
As stated in the Python documentation, if you find yourself using a function from a module repeatedly you can assign it a _local_ name or `alias` function like shown below
```
say_hello = module_greetings.say_hello
```
Now call the alias
```
>>> say_hello('Lisa')
Hello Lisa
```
Another option is to import the function directly by typing
```
>>> from module_greetings import say_hello
>>> say_hello('Betty')
Hello Betty
```
However, as the Python program grows it may happen that different modules contain functions or other content with the same name. Best practice is to preserve the Module global namespace by using the syntax `module_name.function_name` to avoid naming conflicts. 

# Relative Imports