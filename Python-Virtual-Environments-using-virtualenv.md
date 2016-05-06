## Why should you use virtual environments?

When working on multiple (Python) projects, it is often the case the version requirements of one project conflict with those of another one. For instance, your company's project might use django 1.9, but your personal project was built on django 1.7.

If you install Python packages globally, you are bound to run into compatibility issues. Virtual environments aim to solve this problem by providing you with isolated containers (called environments) for your projects, in such a way that the dependencies of one project are completely separate from those of another.

## Meet Virtualenv

`virtualenv` is a tool to create isolated Python environments. In practical terms, it allows you to install packages within a container without causing conflicts with your globally installed packages (or with those of other virtual environments).

### Installing Virtualenv

In the following code snippets, we use `$` to indicate the command line. Do not include this symbol when copying the commands!

If you have pip, just open your terminal and type:

```bash
$ [sudo] pip install virtualenv
```

See the [official documentation](https://virtualenv.pypa.io/en/latest/installation.html) for additional ways on installing virtualenv.

### Usage example

This section contains a step-by-step tutorial for setting up a simple virtual environment. You can easily adapt these steps to you application.

Open your terminal. Create a directory for your Python project, and move inside it:

```bash
$ mkdir my_python_project
$ cd my_python_project
```

Next, setup the virtual environment, named `venv`. You may use any name you like but it is good practice to follow this convention, as other tools - Github's Python gitignore template, for instance - assume your virtual environment is called `venv`.

```bash
$ virtualenv venv
```

This command will generate some output. It sets up a basic python environment with pip for you.

Next, activate the virtual environment:

```bash
$ source venv/bin/activate
```

Your command line should now be preceded by `(venv)`. This indicates you are working within the virtual environment.

Try listing your pip-installed python packages:

```bash
(venv)$ pip list
```
which will list something like this:

```
pip (7.1.2)
setuptools (18.2)
wheel (0.24.0)
```

Wait! Where did all your Python packages go? Nowhere, really. Since you are working within the virtual environment, none of your externally installed packages are available. This is exactly what we want: a clean environment to which we can add packages without fear of version conflicts or broken applications.

Use pip to add packages as you would normally:

```bash
(venv)$ pip install pandas
```
Work on your project while keeping the virtual environment activated. When you are done, don't forget to deactivate it:

```bash
(venv)$ deactivate
```

If you list your pip-installed packages, you should see your global and user Python packages again. The packages you installed while in your virtual environment do not appear.

Good work! You've just learned how to setup a virtual environment for your Python projects. You may replicate these steps everytime to ensure one project's packages or versions don't conflict with another one's.

## Useful resources:

* [Virtualenv official documentation](https://virtualenv.pypa.io/en/latest/)
* [Virtual environments on The Hitchhiker's Guide to Python](http://docs.python-guide.org/en/latest/dev/virtualenvs/)
