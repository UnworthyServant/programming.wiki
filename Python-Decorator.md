* decorators wrap a func, modifying its behavior.
* Apply a decorator to a standard lib func. Math.factorial = debug(math.factorial)
* Register plugins
* decorate methods of a class. E.g. @property, @classmethod, @staticmethod
* Decorators with arguments
* Stateful decorators
* Classes as decorators
* Singleton (better implemented as a global variable in a module)
* Cache return values
* Adding info
* timing functions
* debugging code
* slowing down code

### boilerplate template
```
import functools

def decorator(func):
    @functools.wraps(func)
    def wrapper_decorator(*args, **kwargs):
        # Do something before
        value = func(*args, **kwargs)
        # Do something after
        return value
    return wrapper_decorator
```

### Classes as decorators
a typical implementation of a decorator class needs to implement `__init__()` and `__call__()`
```
import functools

class CountCalls:
    def __init__(self, func):
        functools.update_wrapper(self, func)
        self.func = func
        self.num_calls = 0

    def __call__(self, *args, **kwargs):
        self.num_calls += 1
        print(f"Call {self.num_calls} of {self.func.__name__!r}")
        return self.func(*args, **kwargs)

@CountCalls
def say_whee():
    print("Whee!")
```

### Reference
* https://realpython.com/primer-on-python-decorators/
* python decorator lib: https://wiki.python.org/moin/PythonDecoratorLibrary
* decorator module: https://github.com/micheles/decorator

