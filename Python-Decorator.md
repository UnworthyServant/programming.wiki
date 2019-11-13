* decorators wrap a func, modifying its behavior.
* Apply a decorator to a standard lib func. Math.factorial = debug(math.factorial)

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
