# How to publish a database on PyPI 

This tutorial describes the steps to make a database public on PyPI. For that we are assuming that you have already the database on a Git repository in a satellite package format.

## The setup.py

You should check:
  - The **name** variable: This name will be the name of the package on PyPI
  - The **version** variable: As the first version it's recommended to set equals to 1.0.0
  - The **url** variable: You must put the "future" PyPI url, for example: http://pypi.python.org/pypi/xbob.db.YOUR_DB

  - To help the PyPI search engine it's recommended to put some keywords for your package. Just copy and paste this:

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




