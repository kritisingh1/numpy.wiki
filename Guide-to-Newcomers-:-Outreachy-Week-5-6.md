In this post, I'll be talking mainly about NumPy community, projects and areas of work.

## What is NumPy?
Is that even a question? Anyway, I am quoting the official documentation here
NumPy is the fundamental package for scientific computing with Python. It contains among other things:
* a powerful N-dimensional array object
* sophisticated (broadcasting) functions
* tools for integrating C/C++ and Fortran code
* useful linear algebra, Fourier transform, and random number capabilities

For using NumPy in your code, you simply need to do:
`import numpy`
... and, you're good to go. For installation and setup instructions, please visit the [official documentation](https://numpy.org/devdocs/) 
My project is working on improving the NumPy C API documentation. NumPy provides a C-API to enable users to extend the system and get access to the array object for use in other routines. More information [here](https://numpy.org/devdocs/reference/c-api/index.html)

NumPy uses Sphinx to build the documentation, which is highly customizable and offers a variety of options to link pages with headings, markdown, code formatting, code references, etc. NumPy documentation cannot be build without building NumPy from source. All the instructions are available [here](https://numpy.org/devdocs/dev/development_environment.html).

NumPy is a complete different story on the user and developer side, like you don't even realize when it goes from super easy to super complex! What do you do when you get stuck when you don't know the usage of a particular function of a library, refer to its documentation? Yep, working on that was the task here. So, for every function that had to be documented, the starting steps were these,

* `git grep "<function-name>"`
* Go through the code. Too hard to decipher, well lets try it out then?
* How to test? If tweaking around with the Python function, task is easy, open the shell, import numpy and test it out.

But what if it's C?

* Write a unit test in Python which is actually making use of the C function you're playing around with.
* Append the test to an existing suite, or create a new file to keep all clean, and `python3 runtests.py`
And, finally if everything goes well, (means if you don't get any pointer errors, since almost everything in C API is made up of pointers), you're good to go.

Documentation in NumPy follows a standard procedure outlined [here](https://numpy.org/devdocs/docs/howto_document.html) and don't worry if you didn't go through the link before making the pull request, it won't be in until it adheres to the standards :P 

During these two weeks, I worked on the following things:-
