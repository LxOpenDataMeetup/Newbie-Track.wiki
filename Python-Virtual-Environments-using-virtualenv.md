## Why should you use virtual environments?

## Meet Virtualenv

### Installing Virtualenv

### Usage example

This section contains a step-by-step tutorial for setting up a simple virtual environment. You can easily adapt these steps to you application.

Open your terminal. In the following code snippets, we use `$` to indicate the command line. Do not include this symbol when copying the commands!

Start by creating a directory where your Python project will be, and move inside that directory:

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

If you list your pip-installed packages, you should see your global and user Python packages again.

Good work! You've just learned how to setup a virtual environment for your Python projects.

## Useful resources:

* [Virtualenv official documentation](https://virtualenv.pypa.io/en/latest/)
* [Virtual environments on The Hitchhiker's Guide to Python](http://docs.python-guide.org/en/latest/dev/virtualenvs/)
