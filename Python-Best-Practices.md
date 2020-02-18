* dict dispatcher - func, oper
* typing: alias. The type T is consistent with type U if T is a subtype of U or either T or U is Any. 
  * tp=TypeVar("tp",str,float).
  * Optional[str]. Union[None,str].
  * Class as type, string literal for self and forward reference.
  * Callback[[int],int]
  * #type: ignore, mypy.ini
  * stub, MYPYPATH, typeshed
* issubclass(bool,int)
* python -m timeit 'import sys'
* @contextmanager def open(n): f=open(n); yield f; f.close()
* coroutines: line=(yield)
* for/else, not from break
* cvs to json: python -c "import csv,json;print json.dumps(list(csv.reader(open('csv_file.csv'))))"
* one-line constructor:  self.__dict__.update({k: v for k, v in locals().items() if k != 'self'})
* list flatten: .chain.from_iterable(l); itertools.chain(*l)
* python -m cProfile my.py
* python -m http.server
* parallel sort: d=sorted(zip(l1,l2)); l1,l2=zip(*d). zip_longest(). dict(zip(l1,l2)). adict.update(zip(l1,l2)). Loop over multi iterables
* list(enumerate(list,1))
* `from enum import Enum; class Spec(Enum); Spec(1);Spec['c'];Spec.c
* Counter(f) occurrence
* deque double ended queue
* OrderDict keeps its entries sorted as they're initially inserted.
* defaultdict no need of key present
* `__slot__` save mem
* namedtuples is way shorter than defining class: 
`from collections import namedtuple; c=namedtuple('name','age');
c1=c('Joe',23);c1.name`
* func arg unpacking: `tv=(1,0); def f(x,y); f(*tv);` or dict
* slice `[start:end:step]`
* Cache return values: @functools.lru_cache
* Singleton (better implemented as a global variable in a module)
* list, dict, set comprehension
* find index of max: x=[2,1,4,16,8];max((item, i) for i, item in enumerate(x))[1]
* raw and formatted: fr'u \ n v w={2 + 8}'
* sorted(x.items(), key=lambda item: item[1], reverse=True)
* enumerate, reversed, zip(x,y), zip(*x)
* merge dict: x={'u':1};y={'v':2};z={**x,**y,{'w':4}}
* swap: x,y=y,x
* multi assignment: x,*y,z=2,4,8,9
* import this, Zen
* chained assignment, comparison
* Start debug when exception: import traceback; traceback.print_exc(); import pdb; pdb.set_trace(); pdb.post_mortem()
* *args and **kwargs
* Generator
  * Iterable: `__iter__, __getitem__`
  * Iterator: `__next__`
  * Iteration
* Map, Filter, Reduce
* Set: `duplicates = set([x for x in some_list if some_list.count(x) > 1]`

## Deep
* Python interpreter: sys.executable.




