**Description:** pip is a package management system used to install and manage software packages written in Python. Many packages can be found in the Python Package Index (PyPI)

# Mac

instruction link: *http://stackoverflow.com/questions/17271319/installing-pip-on-mac-os-x*

**All you need to do is**

``sudo easy_install pip``

**yeh you did it. You can check you version with ``pip --version``**

***

***

# Windows

instruction link: *http://stackoverflow.com/questions/4750806/how-do-i-install-pip-on-windows*

**As you mentioned pip doesn't include an independent installer, but you can install it with its predecessor easy_install.**

1. Download the last pip version from here: http://pypi.python.org/pypi/pip#downloads

2. Uncompress it

3. Download the last easy installer for Windows: (download the .exe at the bottom of http://pypi.python.org/pypi/setuptools ). Install it.

4. copy the uncompressed pip folder content into C:\Python2x\ folder (don't copy the whole folder into it, just the content), because python command doesn't work outside C:\Python2x folder and then run:  python setup.py install

5. Add your python C:\Python2x\Scripts to the path

**You are done. Now you can use pip install package to easily install packages as in Linux :)**