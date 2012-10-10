# How to publish a database API on PyPI

This tutorial describes the steps to make a database API public on PyPI. For that, we are assuming that you have already the database on a Git repository in a satellite package format.

## The setup.py

You should check:
  - The **name** variable: This name will be the name of the package on PyPI
  - The **version** variable: As the first version, it's recommended to set equals to 1.0.0
  - The **url** variable: You must set the "future" PyPI url, for example: http://pypi.python.org/pypi/xbob.db.YOUR_DB

  - To help the PyPI search engine, it's recommended to set some keywords for your package. Just copy and paste this:

```sh
setup (
...

classifiers = [
      'Development Status :: 5 - Production/Stable',
      'Intended Audience :: Science/Research',
      'License :: OSI Approved :: GNU General Public License v3 (GPLv3)',
      'Natural Language :: English',
      'Programming Language :: Python',
      'Topic :: Scientific/Engineering :: Artificial Intelligence',
      'Topic :: Database :: Front-Ends',
      ],

...
)
```
## The buildout.cfg

Usually we use the "external" plugin in order to use some facilities such as: use your own compiled version of bob, linking to some resource on file system or in a git repository and so on. If your package do not depend on this resources, it's recommended to remove the external plugin. For this you have to:

  - Remove the external keyword in the variable **parts**
  - Remove the resources set in the **[external]** space
  - Remove the resources set in the **[sources]** space
  - Remove the mr.developer recipe
```sh
extensions = mr.developer
auto-checkout = *
```
##The database file

You must to be sure that the *.sql3 files (if you have it) is in the package directory.

##Registering the package

Now you are ready to register the package. For this you must to have an account on PyPI.
In the package directory type:
```sh
python setup.py register
python setup.py sdist --format zip upload
```
This two lines will register the package and will upload a zip file with the entire package.

##The setup.py (again)

Now, you have already you database on PyPI, but you have to run one more step. The automatic build system is programmed to get the newest version of the database packages (now is on the PyPI). You must set a higher value in the **version** variable and push this modification in the aggregator (https://github.com/bioidiap/xbob.db.aggregator).

Now it's ok ;-)