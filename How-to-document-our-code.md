
**How to document our code**
=============================

**Doxygen** is a tool that parses the sources and generates our documentation. The documentation is written within code, and is thus relatively easy to keep up to date. Doxygen can cross reference documentation and code, so that the reader of a document can easily refer to the actual code.

On this page we will explain:

   1. How to put comments in our code such that doxygen incorporates them in the documentation it generates.
   2. Ways to structure the contents of a comment block such that the output looks good.


Documenting C++ Code
--------------------

We document C++ code in two ways:

1. By writing documentation blocks for all public or protected C++ components (namespaces, types, methods, functions, and constants).

2. By commenting our code internally with C++ comments (``//`` or ``/* .. */``).

   These comments are meant to be read only by developers reading and editing the source code.






Documenting Python Code
-----------------------

For Python there is a standard way of documenting the code using so called documentation strings ("""). Such strings are stored in doc and can be retrieved at runtime. Doxygen will extract such comments and assume they have to be represented in a preformatted way.

::
      
      """@package docstring
         Documentation for this module.
 
         More details.
      """
 
     def func():
         """Documentation for a function.
            More details.
         """
         pass
 
     class PyClass:
         """Documentation for a class.
 
            More details.
         """
   
        def __init__(self):
             """The constructor."""
            self._memVar = 0;
   
        def PyMethod(self):
            """Documentation for a method."""
            pass
