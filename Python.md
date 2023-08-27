# pipenv

- how to know if there's a virtual environment for the current dir? 
- can all virtual environments be listed somehow? 
- does pipenv produce a Pipfile and a Pipfile.lock?
- how does pipenv interact with docker? 

- `pipenv shell` - enter virtual environment
- `python` - enter python shell
- `quit()` - exit python shell
- `exit` - exit virtual environment
- [pipenv cheatsheet](https://gist.github.com/bradtraversy/c70a93d6536ed63786c434707b898d55)

```sh
# check path
python
import sys
sys.executable # '/Users/aaroncarver/.local/share/virtualenvs/python-KrMItxyN/bin/python3'
quit()
```

# Packages

- `pipenv install camelcase` - install 'camelcase' from pypi, add it to Pipfile
- `pipenv uninstall camelcase` - unintsall 'camelcase'
- `pipenv install nose --dev` - install 'nose' as dev package
- `pipenv install -r ./requirements.txt` - install packages from 'requirements.txt'

```txt
<!-- example requirements.txt -->

Django==2.2.13
Pillow==6.2.0
psycopg2==2.7.5
psycopg2-binary==2.7.5
pytz==2018.5
```

# Variable names use snake_case

- snake_case_is_standard_for_multi-word_variable_names
- for numbers, too: 1_000_000

# Python Iterable Data Structures - List, Tuple, Dictionary, Set

## List

```py
foo_list = [1, 2, 3, 'example', 3.132, [4, 5, 6]]
```

- can store elements of any data type
- order is preserved, can access elements by their index
- mutable

## Tuple

```py
foo_tuple = (1, 2, 3, 'example', 3.132, (4, 5, 6))
```

- immutable List

## Set

```py
foo_set = {1, 2, 3, 'example', 3.132, (4, 5, 6)}
```

- unordered, cannot be indexed
- unique elements (removes duplicates)
- mutable

## Dictionary

```py
foo_dict = {'apple': 1, 'banana': 2, 'orange': 3}
```

- unordered, but can access values by their keys
- key-value pairs - immutable keys (strings, numbers, or tuples), values can be any type
- mutable

# Some useful functions

```py
any() # check for a single `True` value, returns boolean
all() # checks for all `True` values, returns boolean
```

# Formatting strings

- [Format Specification mini-language](https://docs.python.org/3/library/string.html#format-specification-mini-language)

```py
'String with variables like {} and {}'.format('foo', 42)
'String with variables like {0} and {1}'.format('foo', 42)
'String with variables like {foo} and {num}'.format(foo='foo', num=42)
'Num foo = {:>10.1f}'.format(42.12345) # right-align
'Num foo = {:<10.1f}'.format(42.12345) # left-align
'Num foo = {:^10.1f}'.format(42.12345) # center-align
'Num foo = {:-^10.1f}'.format(42.12345) # add dasshes
```

## Classes

```py
# define
class Car:
    top_speed = 100

    def drive(self):
        print("I am driving, but not faster than {}mph".format(self.top_speed))


# instantiate
car = Car()

# invoke a method
car.drive()
```