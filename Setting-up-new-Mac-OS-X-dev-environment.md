Moving to a new Mac, thus setting up dev env all over.

Mostly following https://sourabhbajaj.com/mac-setup/Python/

A few issues encountered this time (Nov. 2, 2019):

### use pyenv NOT homebrew

### use 3.7 not 3.8 (scipy not ready)

### pandas downgrade:

ImportError: cannot import name 'StringIO' from 'pandas.compat' (/Users/shuzhao/.pyenv/versions/3.7.4/lib/python3.7/site-packages/pandas/compat/__init__.py)
➜  hiconet git:(master) ✗ pip install pandas~=0.24.2

### Matplotlib on OSX

ImportError: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends. If you are using (Ana)Conda please install python.app and replace the use of 'python' with 'pythonw'. See 'Working with Matplotlib on OSX' in the Matplotlib FAQ for more information.

➜  hiconet git:(master) ✗ cat > ~/.matplotlib/matplotlibrc
backend: TkAgg
➜  hiconet git:(master) ✗ cat ~/.matplotlib/matplotlibrc  
backend: TkAgg

### running into Tkinter problem

ModuleNotFoundError: No module named '_tkinter'



***

Halted for now on the Tk issue. 

Use Docker for now.

``docker pull continuumio/anaconda3``
 
``docker run -i -t -v /Users/shuzhao/w/ImmPort:/home continuumio/anaconda3``

https://hub.docker.com/r/continuumio/anaconda3

https://github.com/wsargent/docker-cheat-sheet



