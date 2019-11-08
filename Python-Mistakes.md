* **Misusing expressions as defaults for function arguments**. 
def foo(bar=[]):...
the default value for a function argument is only evaluated once, at the time that the function is defined

* **Using class variables incorrectly** mro

* **Specifying parameters incorrectly for an exception block**. Correct: except (ValueError, IndexError) as e:

* **Misunderstanding Python scope rules**. LEGB rule, which is shorthand for Local, Enclosing, Global, Built-in.

* **Modifying a list while iterating over it**. 

* **Confusing how Python binds variables in closures**. return [lambda x, i=i : i * x for i in range(5)]

* **Creating circular module dependencies**

* **Name clashing with Python Standard Library modules**

* **Misusing the __del__ method**. 

https://www.toptal.com/python/top-10-mistakes-that-python-programmers-make

