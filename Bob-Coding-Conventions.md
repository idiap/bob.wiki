**Coding conventions** are an important aspect for large software libraries designed by several people. This should help to create an API which is *consistent*, and hence make the life of the user easier. 

Bob is written in a mix of C++ and Python. Therefore, we have chosen to rely on existing coding conventions whenever possible. Here are the ones we consider:

* [c++](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/doc/GuidelinesCxxDevelopment.html)
* [Python](http://www.idiap.ch/software/bob/docs/nightlies/last/bob/sphinx/html/doc/PythonDevelopment.html#python-coding-guidelines)

In addition, there are some aspects which are specific to the bob library. We discuss some of them below:

# Issue 1
At the C++ level, the user **should be responsible** of allocating the output. In contrast, in Python, it is nicer to have, two variants, a direct binding of the C++ version, and a version which allocates and returns the output.

### Coding convention 1
> Python bindings should provide both a function with the same API as the C++ one, and a variant of this function which allocates and returns the output. 

# Issue 2 
Many classes (or functions) of the library process some input and return and some output. Eventually, the library might check that the given parameters have the correct type and function. This leads to two different functions: One which does not check the parameters, and another one which check them but is slower.

*TODO*: Discuss and set coding conventions for both C++ and Python

*Option 1*: operator() for the fast version and forward() for the slower one, both in Python and C++. 

-> *Issue*: This works well for classes, but what about functions?

*Example*: cf. LinearMachine

*Option 2*: Add an optional parameter "enable_checks=False" to the python bindings of the __call__ function. In the bindings, use either the forward_() or the forward() method depending on the value of "enable_checks".



# Issue 3
A consequence of the above methods is that the Python bindings require the same kind of operations twice (e.g. to call forward() on one hand, and operator() on the other hand). Is there a way to factorize the code for the binding, and hence respect the DRY rule?

*TODO*: Discuss and set coding conventions for both C++ and Python

# Issue 4
Sub-namespaces inside a module namespace? For a particular processing function, there is often a need to create another function which returns the expected shape of the output given some input or create an enumeration for some argument type. This might be done in a sub-namespace inside the namespace of the bob module.

*TODO*: Discuss and set coding conventions for both C++ and Python