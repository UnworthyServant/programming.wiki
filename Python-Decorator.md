* decorators wrap a func, modifying its behavior.
* Apply a decorator to a standard lib func. Math.factorial = debug(math.factorial)
* Register plugins
* decorate methods of a class. E.g. @property, @classmethod, @staticmethod
* Decorators with arguments
* Stateful decorators


### Use cases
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
### Reference
* https://realpython.com/primer-on-python-decorators/
