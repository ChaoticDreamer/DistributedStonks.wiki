# Advantages of Modular Programming
When developing a software application consisting of various tasks and subtasks, it's useful to organise the tasks into modules (a sub-program) and/or packages that are focused on a common domain like a user interface, data storage, or data analysis.  This approach allows a team of developers to work simultaneously on the various components of the software application at a smaller scale rather than at the global scale of the software application.

Furthermore, dividing the program into smaller sub-programs improves code **readability**, **reusability**, and **testability**.  Readability implies a clear understanding of the function and purpose of the software.  Since a program module can be enabled as a user-defined function, there is clarity into what purpose the module serves. As a separate unit, it can be re-used in other programs reducing redundant code. And, modular programs make errors easier to diagnose, since it can be narrowed down to a function in a particular module. This allows tests to be ran independent of the other software components.  Together, these characteristics allow for **maintainability** of the software in the long-term.

# Writing a Python Software Module
The Python Documentation has a very nice tutorial section titled [Modules](https://docs.python.org/3/tutorial/modules.html), which we refer to the reader for an in-depth view into writing a Python module. In this section, we summarise a bit of the information and present some examples.

In Python, a module is a `.py` file containing Python definitions and statements that will get _imported_ into other modules or into the _main_ module (i.e. the program/script that runs at the top-level).  The name of the module (a string) is the value assigned to the global variable `__name__`. Let's create a Python module right now. Open a text editor and add the following function `say_hello` that accepts a string argument `name`.  When it is called it will return a greeting "Hello, {name}" 

```python
def say_hello(name):
   print("Hello, {}".format(name))
```
Now save the file as `module_greetings.py`. And voilà, there is your python module.  Perhaps, you're wondering "_Isn't this just a Python program though? As in, can't I just run it like it was a python script by just typing_ `python module_greetings.py` _?_". Actually, you can like below

```python
>>> python module_greetings.py
```
But, it won't print anything to screen because the function `say_hello` hasn't been called anywhere in the module. 

You can add more content to a python module such as variables (e.g. strings, lists, tuples, dictionaries), functions, and classes.  Again the idea is that a module is a subprogram for performing a specific task of the application.  In the next section, we see how to import a module.

# Importing a Python Module

For the first example of importing a Python module, let's open a Python Interpreter (e.g. python or ipython) to run an interactive Python session.  At the command prompt, import the module `module_greetings.py` by typing 

```python
>>> import module_greetings
```
We now want to call the function `say_hello` in the module and provide it a string argument `"Carl"` in place of name.  If you type `say_hello("Carl")` you will get the error called `NameError` shown below

```python
>>> say_hello("Carl")
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'say_hello' is not defined
```
This type of error is raised when an invalid variable or function name is called.  Perhaps, you're wondering, "_we just defined `say_hello` in our module which we imported into this Python session. Why didn't the Python interpreter find it?_" The short answer is that it's because the interpreter did not import the function inside the module with the `import module_greetings` command.  The long answer is that as a result it did not find it in the global [namespace](https://betterprogramming.pub/namespacing-with-python-79574d125564) of the Python interpreter; the function lives in the Module global namespace. Therefore, to call the functions or variables inside the module after _importing it_, one must include the `<module-name>` as a prefix followed by a `.` and then `<function-name>` or `<variable-name>` or `<class-name>` (e.g. `<module-name>.<function-name>`). Using this syntax, we see now that we can call the function `say_hello`

```python
>>> module_greetings.say_hello("Carl")
Hello Carl
``` 
As stated in the Python documentation, if you find yourself using a function from a module repeatedly you can assign it a _local_ name or an _alias_ like shown below

```python
>>> say_hello = module_greetings.say_hello
```

Now call the alias

```python
>>> say_hello("Lisa")
Hello Lisa
```
Another option is to import the function directly by typing

```python
>>> from module_greetings import say_hello
>>> say_hello("Betty")
Hello Betty
```

However, as the Python program grows it may happen that different modules contain functions or other content with the same name. Best practice is to preserve the Module global namespace by using the syntax `<module-name>.<function-name>` to avoid naming conflicts. 

# Importing a Module into another Module

In the previous section, we saw how to import a module in an interactive Python session.  As mentioned earlier, a module, itself, can import other modules.  When importing other modules it is customary (although not necessary) to list all import statements at the beginning of a module.   We will illustrate this in the next example, where we will write two modules and one imports the contents of another.  We will also demonstrate how to run a module independently. The first module named `user_greetings.py` contains the function `welcome_user()` shown below

```python
""" Module user_greetings.py """

def welcome_user(name):
	print("Welcome, {}!".format(name))
```

that accepts a `str` argument `name` and returns the message `Welcome, {name}!`. So if `name="Karen"` the return message would be: `Welcome, Karen!`.  You can test this module directly by adding an additional line to call the function, e.g. `welcome_user("Karen")`.  A better and safer approach is to add the conditional `if __name__ == "__main__":` somewhere at the bottom of your module. Then call the function like this: 

```python
""" Module user_greetings.py """

def welcome_user(name):
	print("Welcome, {}!".format(name))

if __name__ == "__main__":
	welcome_user("Karen")
```
As explained in [stack overflow](https://stackoverflow.com/questions/419163/what-does-if-name-main-do), the conditional at the bottom prevents the script from being run unintentionally.  It also provides a way to do some quick checks of the program. Although the proper way to test a module is to write a separate `tests` module for performing tests (a topic to be covered soon!). 

So, you can treat the module as though it were the main program and run it with the command

```python
>>> python user_greetings.py
```
The Python interpreter will automatically make the assignment `__name__ == main` and will execute the following function call `welcome_user("Karen")`

```python
>>> python user_greetings.py
Welcome, Karen!
```
  
Now we turn to the second module called `user_info.py`. The purpose of this module is to collect information like first name and last name. This is a friendly application. When the user enters his/her/their information to the prompt, the program will send a polite personal message with the function `welcome_user()`. 

At the top of the module is the import statement `import user_greetings.py`.  Following a few lines down, we define a Class `UserInfo`, where we follow the Python [PEP8](https://www.python.org/dev/peps/pep-0008/#descriptive-naming-styles) Style Guide naming conventions for functions and Classes.  

```python
"""  Module user_info.py """

import user_greetings

class UserInfo():
   # Used CapWords convention for naming class UserInfo
   def __init__(self,first_name=None,last_name=None):
      self.first_name = first_name
      self.last_name = last_name

   def get_fullname(self):
      fullname = input("Please enter your first and last name: ")
      names = fullname.split()
 
      if len(names)==2:
         self.first_name = names[0]
         self.last_name = names[1]
   
         user_greetings.welcome_user(self.first_name)
         
      else:
         print("You have provided an invalid entry.")

if __name__ == "__main__":
   # class instantiation
   newuser = UserInfo()

   # ask user to enter full name
   newuser.get_fullname()
```
There is quite a bit to unpack here. The class `UserInfo` consists of two methods: `__init__()` and `get_fullname()`.  

The first method `__init__` is a [Python class constructor](https://www.askpython.com/python/oops/python-class-constructor-init-function). It accepts three arguments: `self`, `first_name`, and `last_name`.  The first argument `self` refers to the object being created in the instantiation. The remaining arguments `first_name` and `last_name` are by default set to `None`; they will later be updated when the user has entered his/her/their full name.  

The second method `get_fullname()` has a single argument `self` which again refers to the object, and binds the object instance to this method. Inside the second method the user is prompted with the [input](https://www.geeksforgeeks.org/taking-input-in-python/) function to enter their first and last names. This string is assigned to the variable `fullname`. Assuming a space separation between first and last names, the `split()` method is used to partition the string and store the result in the list `names`. There is a conditional to evaluate the size of the `names` (i.e. whether it contains two items: `names[0]` and `names[1]` for first and last names, respectively).  If _True_, then assign these values to the Class attributes `self.first_name` and `self.last_name`.  Then call the `welcome_user()` method from the module `user_greetings` by referencing the name of the module first `user_greetings.welcome_user(self.first_name)` providing the `self.first_name` as an argument. This should return the `Welcome, {self.first_name}!` message. If _False_, then return the message `"You have provided an invalid entry."`

At the bottom of the module, you see the `if __name__ == "__main__"` in order to run the `user_info.py` module as a program.  There are two commands for the class instantiation and to prompt the user for the full name.

The `user_info.py` script can be executed with the command: `python user_info.py`.

Okay, in this section we saw how to import a module into another module and use its contents e.g. a function. In the next section, we will present how to bundle a collection of modules into a Python `Package` and import them into a module.

# Creating a Python Package

As stated previously, a "Package" is a collection of modules.  In practice, it is just a directory containing a set of modules as illustrated below: 

```
a_package
├── module_a.py
├── module_b.py
└── module_c.py
```
A package can contain modules as well as a sub-package or sub-packages of modules.

```
a_package
├── module_a.py
├── module_b.py
├── module_c.py
└── a_subpackage
    ├── module_d.py
    ├── module_e.py
    └── module_f.py
```
Each module in the package are related in some way, but each performs a different task.  When creating a Python package from which a module(s) are to be imported it is essential that the package contains `__init__.py` file. 

```
python_package
├── __init__.py
├── module_a.py
├── module_b.py
├── module_c.py
└── python_subpackage
    ├── __init__.py
    ├── module_d.py
    ├── module_e.py
    └── module_f.py
```

This file can be empty or can contain some code.  The reason is that the presence of the `__init__.py` file is a signal to the Python interpreter that this directory is a package.  This is explained in [Section 6.4 ](https://docs.python.org/3/tutorial/modules.html) of the Python documentation. When running a program that imports a module, Python first searches the directory of the built-in modules (i.e. modules provided along with your Python installation). If not found there, the Python interpreter then searches the directories in the [sys.path](https://www.geeksforgeeks.org/sys-path-in-python/), a built-in variable of the [sys](https://docs.python.org/3/library/sys.html) module that lists all of the directories the Python interpreter will search. You can open up a Python session and enter `import sys` and get a print out of the directories enter `sys.path`.

```python
>>> import sys
>>> sys.path
['', '/usr/local/Cellar/python@3.9/3.9.1_6/Frameworks/Python.framework/Versions/3.9/lib/python39.zip', '/usr/local/Cellar/python@3.9/3.9.1_6/Frameworks/Python.framework/Versions/3.9/lib/python3.9', '/usr/local/Cellar/python@3.9/3.9.1_6/Frameworks/Python.framework/Versions/3.9/lib/python3.9/lib-dynload', '/usr/local/lib/python3.9/site-packages', '/usr/local/Cellar/protobuf/3.14.0/libexec/lib/python3.9/site-packages']
```
The first item `''` in the list refers to the current directory (i.e. the current directory where the Python session was initiated or where the script was launched). It is possible to modify `sys.path` by adding more paths to other modules, but the convenient solution is just to add `__init__.py` in each package.

## Using a Python Package

To import a module from a Python package, one has to use dotted notation like in the following example:

```python
import package_name.module_name
```  

Importing a module from a sub-package requires the dot prefix of `package.sub-package.module` like shown below

```python
import package_name.subpackage_name.module_name
```
Here's another way to import a module in a sub-package  

```python
from package_name.subpackage_name import module_name
```
In the latter case, the keyword `from` tells the Python interpreter to import a specific package or module _from_ the name of the package or sub-package directory.  Note: this also applies to specific imports of a variable, function or class.

One could use either option for importing, but how the contents of the module are called will differ according to the option. Say there is a function in the module that is to be used. See below for two examples of how this function would be called: 

```python
import package_name.subpackage_name.module_name

package_name.subpackage_name.module_name.function()
```
and

```python
from package_name.subpackage_name import module_name

module_name.function()
```

Both ways are equivalent just that in the first case leads to a long name. These types of imports are called _absolute imports_. You can read more about them [here](https://towardsdatascience.com/how-to-fix-modulenotfounderror-and-importerror-248ce5b69b1c).  Again this avoids name collisions, but aliases could be used as illustrated earlier.

Before moving onto the next section on executing a Python package, I want to mention two ways to import modules between sub packages. Let's say you were developing a Python package with the structure below.

```
python_package
├── __init__.py
├── package_api.py
└── python_subpackage1
    ├── __init__.py
    ├── module_a.py
    ├── module_b.py
    └── module_c.py
└── python_subpackage2
    ├── __init__.py
    ├── module_d.py
    ├── module_e.py
    └── module_f.py
```
Consider the case where `module_a` in `python_subpackage1` imports `module_b` also in `python_subpackage1`.  Below are two ways to do the import

```python
from . import module_b
from ..python_subpackage1 import module_b
```
These types of imports are called _relative imports_.  The `.` tells the Python interpreter to import the module located in the same directory. The `..` tells the Python interpreter to import the module located up one-level in the `python_subpackage1` directory.

Perhaps, you're wondering "_why can't I use the import statement_ `import module_b` _directly like you explained earlier?_". Doing a direct import results in the following error `ModuleNotFoundError: No module named 'module_b'`.

To avoid this error do either an _absolute import_ (discussed above) or the _relative import_.  

## Executing a Python Package
Now we are going to demonstrate how to execute a Python package as well as run sub-package modules for testing.  One very important point to know is that where you run the code or module matters especially if one of the subpackage modules does a relative import.  If you launch the Python interpreter `python module` while inside the subpackage directory containing the module, the Python interpreter will not know that the module is part of a package.

We are going to break this all down with an illustration. But, note we will not present all the Python modules written in this example.  Alright, so let's say we are developing a Python package called `space_oddity`. At the top-level, there is a file called `space_oddity_main.py`, which is the main module. This package also contains three sub-package modules `astronaut`, `groundcontrol`, `spaceship`. Each contains their own modules. The Python package structure is shown below:

```
space_oddity
├── __init__.py
├── space_oddity_main.py
├── astronaut
│   ├── __init__.py
│   └── majortom.py
├── groundcontrol
│   ├── __init__.py
│   └── groundctrl.py
└── spaceship
    ├── __init__.py
    ├── engine.py
    ├── ignition.py
    └── tincan.py
```

Let's start from the top-level with `space_oddity_main.py`.  As shown below, it imports two modules `groundctrl` and `majortom` from the two sub packages: `groundcontrol` and `astronaut`, respectively.   

```python
""" main space_oddity_main.py """

from space_oddity.groundcontrol import groundctrl
from space_oddity.astronaut import majortom

def main():
   groundctrl.main_ground_ctrl()
   majortom.main_majortom()

if __name__ == "__main__":
   main()
```
Inside the `main` function, two functions: `groundctrl.main_ground_ctrl()` and `majortom.main_majortom()` are called.  
To run `space_oddity_main.py` module, you need to be outside of the package directory and use the following command

```python
python -m space_oddity.space_oddity_main
```
As explained in the [Python doc](https://docs.python.org/3/using/cmdline.html#cmdoption-m), this flag tells the Python interpreter to search `sys.path` for the module and to run it like the main program. The `<module-name>=package_name.module_name` (without `.py`).

Let's say in building this package we want to test relative imports between two different sub packages: `spaceship` and `groundcontrol`.
In the `spaceship` subpackage, the module `tincan.py` contains a class `SpaceShip`.  As shown below in module `groundctrl.py`, we use the syntax for relative imports (i.e. `from ..<package-name> import <module-name>`) to import the module `tincan` and then create an object `so_spaceship` by class instantiation.

```python
""" module groundctrl.py """

from ..spaceship import tincan

so_spaceship = tincan.SpaceShip()
```
<details><summary>Click to view code block</summary>
<p>

```python
def _prepare_takeoff():
   msg = _contact_major_tom()
   print(msg)
   print(msg)

def _contact_major_tom():
   return("Ground Control to Major Tom.")

def _instruct_proteinpills_helmet():
   print("Take your protein pills and put your helmet on.")

def _commence_countdown():
  
   for i in range(10,0,-1):
      if i==10:
         msg = str(i) + ' '
         msg += _contact_major_tom()
         print("%s" % msg)
      elif i==6:
         so_spaceship.turn_engine_on()

         if so_spaceship.spaceship_engine.engine_on:
            print("{} Commencing countdown. Engines on.".format(i))

      elif i==2:      
         so_spaceship.check_ignition()
         
         if so_spaceship.spaceship_ignition.ignition_check:
            print(i)
            print("Check ignition")
      elif i==1:
            print("{} and May God's love be with you.".format(i))
            _announce_liftoff()
            so_spaceship.do_liftoff()
      else:
         print(i)

def _announce_liftoff():
      print("Liftoff")

def _inform_grade():
   print("You've really made the grade.")

def _ask_about_shirts():
   print("And the papers want to know whose shirts you wear.")

def _instruct_exit_capsule():
   print("Now it's time to leave the capsule if you dare.")

def main_ground_ctrl():
   _prepare_takeoff()
   _instruct_proteinpills_helmet()
   _contact_major_tom()
   _commence_countdown()
   msg = "This is" + ' '
   msg += _contact_major_tom()
   print(msg)
   _inform_grade()
   _ask_about_shirts()
   _instruct_exit_capsule()
```
</p>
</details>

```python
if __name__ == "__main__":
   main_ground_ctrl()

```
Finally, as you can see when the module is ran as a script (i.e.`if __name__=="__main__"`) there is a function `main_ground_ctrl()` that calls a bunch of internal functions (hidden for the sake of simplicity, but you can click to view). To execute the `groundctrl.py` module, similarly to above you use the command

```python
python -m space_oddity.groundcontrol.groundctrl
```
Do you see the pattern? it is `python -m <package-name>.<subpackage-name>.<module-name>`. That's essentially the way to execute individual modules in your Python package. It's very useful for testing.

Alright, so that's the gist of creating, importing and executing Python modules and packages.  It will take some practice to get accustomed to the Python syntax.  In case you're wondering the last example was inspired by the lyrics of David Bowie's _Space Oddity_. It was fun practice.  If you want to get extra practice in modular programming in Python and can't come up with any applications, pick your favourite song and try creating a Python package from it.  

Lastly, we want to emphasize there is more to modular programming in Python than covered in this tutorial.  For example, there are other methods to inform the Python interpreter of the location modules in the Python directory by updating the `sys.path` (mentioned earlier) or creating a `setup.py` script.  Also, we did not cover packaging a Python project (explained [here](https://packaging.python.org/en/latest/tutorials/packaging-projects/) in the Python documentation). These are tutorials for another day. :) 

Nevertheless, the concepts presented here are enough to start working on the Distributed Stonks app!