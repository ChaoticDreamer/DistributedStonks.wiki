Here you will learn how to write and import custom Python modules for the Distributed Stonks web app with [Streamlit](https://streamlit.io), an open source Python framework that enables the building of web applications with basically little-to-no effort. 

If you're new to the concept of modular programming in Python, I recommend checking out the other tutorial in the DS wiki: [Writing and Using Python Modules](https://github.com/ChaoticDreamer/DistributedStonks/wiki/Writing-and-Using-Python-Modules) that introduces the general concepts to writing and using Python modules and packages. Importing Python modules with Streamlit differs slightly leading to incompatibility issues; therefore, it's important to be aware of the more commonplace Python framework. In this tutorial with Streamlit, we'll be sure to highlight the differences.

Alright let's get started.  We'll begin first with a discussion of the Distributed Stonks project format.

# Distributed Stonks Project Structure
The Distributed Stonks project is still in development phase.  If you have taken a look at the `develop` branch in the Distributed Stonks (DS) [git repo](https://github.com/ChaoticDreamer/DistributedStonks/tree/develop), you will have seen a README.md along with several other folders; some of which contain sub-directories.  We show below the directory tree structure for Distributed Stonks

```
DistributedStonks
├── README.md
├── architecture
│   ├── subsystem_architecture.key
│   └── subsystem_architecture.pdf
├── ds_app
│   ├── __init__.py
│   ├── ds_streamlit.py
│   ├── risk
│   │   ├── __init__.py
│   │   ├── risk_beta.py
│   │   └── risk_fairvalue.py
│   ├── stock
│   │   ├── __init__.py
│   │   └── yahoo_finance.py
│   └── ui
│       ├── __init__.py
│       ├── user_error500.py
│       └── user_interface.py
└── examples
    ├── myconfig
    │   └── myconfig.py
    ├── stock_eval.v1.py
    ├── streamlit_sample.py
    └── test_streamlit.py

```
The first folder labelled `architecture` contains two files: `subsystem_architecture.key` and `subsystem_architecture.pdf`, which is a diagram showing the primary software components used to run the software commonly referred to as Tech Stack.

The second folder titled `ds_app` is a Python software package and the primary focus for this tutorial. It contains three sub-packages: `risk`, `stock`, and `ui` for the various feature components of the DS web app. All of the software content for the web application will be stored in this package.  It is this directory which will be deployed when launching the application. In the next section, we will discuss its file structure and content in finer detail.

The third folder named `examples` is simply a folder containing various example test python scripts used to build prototypes for a stock evaluator with Streamlit. The `subfolder` labelled `myconfig` which contains a `.py` file is a module that is used in `test_streamlit.py` to test module imports.

The project has a few missing items to be added shortly.  For example, we soon add a fourth folder labelled `tests`.  The purpose of the `tests` folder is store all of the unit tests for each of the modules in the `ds_app`.  To deploy the DS web application with Streamlit Cloud requires adding a `requirements.txt` listing Python dependencies (e.g. `numpy`, `pandas`, etc.).  These are on our list of "To-Dos".

In the next section, we will take a closer look at the `ds_app` Python package developed using Streamlit. 

# Building the `ds_app` Python Package with Streamlit
Focusing in on the `ds_app`, we shall now discuss its the package contents in more detail. We start at the top-level in the ds_app tree diagram which we re-display below. 

```
ds_app
├── __init__.py
├── ds_streamlit.py
├── risk
│   ├── __init__.py
│   ├── risk_beta.py
│   └── risk_fairvalue.py
├── stock
│   ├── __init__.py
│   └── yahoo_finance.py
└── ui
    ├── __init__.py
    ├── user_error500.py
    └── user_interface.py
```

Here we see two Python scripts: an empty `__init__.py` and the Python script `ds_streamlit.py`.
If you're familiar with building Python packages, you'll know that the presence of empty `__init__.py` scripts in each module is to notify the Python interpreter that the module is a Python package.  The second script launches the web application for the risk evaluation. Let's take a look at its contents below.

```python
# This file is part of ds_app.
#
# Developed for the Code With Me Distributed Stonks Project.
#
import streamlit as st
import ui.user_interface as ui

HTML = """<!DOCTYPE html>
<html>
<head>
<title>Code_With_Me Using Python</title>
<style>
    h1{
        text-align: center;
    }
    img {
        width:100%;
        height:100%;
    }
</style
</head>
<h1>
    <i>
        <font size="9" face ="verdana" color ="lightblue" margin:5px>Distributed Stoncks </br> Risk Evaluator</font>
    </i>
</h1>
<img src="https://res.cloudinary.com/emerline/image/upload/v1605796379/zj4tre4h0yf3eefwg8u7.jpg" alt="res.cloudinary.com">
</body>
</html>"""

st.write(HTML,unsafe_allow_html=True)

if __name__ == "__main__":
   ui.get_ticker_input()
```
