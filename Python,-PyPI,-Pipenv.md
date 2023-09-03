# Pipenv

- [Docs](https://pipenv.pypa.io/en/latest/)
- [CLI reference](https://pipenv.pypa.io/en/latest/cli/)
- [pipenv for Docker Containers](https://pipenv.pypa.io/en/latest/docker/)
  - [demo, untested](https://www.youtube.com/watch?v=X0KQvK6kAW4&ab_channel=JonathanMeier)

### notes
- Pipfile marks the root dir of a pipenv shell
  - the Pipfile contains the dependencies, their download source, and the python version
- Each Pipfile has a corresponding folder, based on the filepath, usually stored in: `~/.local/share/virtualenvs`
  - to remove that, either run `pipenv --rm` from the dir with the Pipefile, or delete both the Pipfile and its folder inside `~/.local/share/virtualenvs`
- run `pipenv run pip show pydantic` to see the specific version installed when a package, such as `pydantic`, has a range in the Pipfile 

### packages
- `pipenv install` - install all packages from Pipfile and update Pipfile.lock
- `pipenv sync` - install all packages as specified in the Pipfile.lock, without modifying the Pipfile.lock
- `pipenv install camelcase` - install 'camelcase' from pypi, add it to Pipfile
- `pipenv uninstall camelcase` - unintsall 'camelcase'
- `pipenv install nose --dev` - install 'nose' as dev package
- `pipenv install -r ./requirements.txt` - install all packages from 'requirements.txt'
- `pipenv update` - after updating the Pipfile (e.g. to pin a package version), update the dependencies and Pipfile.lock 
- `pipenv graph` - see the installed dependency versions and dependency graph

### Deployment
#### Generate a `requirements.txt` file](https://pipenv.pypa.io/en/latest/advanced/#generating-a-requirements-txt)

```sh
# if no Pipfile.lock has been created yet, create one:
pipenv lock
```

```sh
# transfer (prod only) Pipfile.lock dependencies to requirements.txt
pipenv requirements > requirements.txt
```

```sh
# or include dev dependencies too
pipenv requirements --dev > requirements.txt
```

```sh
# the equivalent for dev dependencies only
pipenv requirements --dev-only > requirements.txt
```

####  [Docker multi-stage build](https://docs.docker.com/build/building/multi-stage/)
- [FastAPI Docker image using Poetry package manager for Python](https://fastapi.tiangolo.com/deployment/docker/#docker-image-with-poetry)

### other
- `pipenv shell` - run shell if Pipfile present in dir, otherwise spawn new venv and Pipfile
- `exit` - exit shell
- `pipenv --rm` - remove a virtualenv
```sh
# check path
python
import sys
sys.executable # '/Users/aaroncarver/.local/share/virtualenvs/python-KrMItxyN/bin/python3'
quit()
```

# PyPI 

### Development
* [mypy](https://pypi.org/project/mypy/) - static type checker
* [ruff](https://pypi.org/project/ruff/) - linting
* [black](https://pypi.org/project/black/) - code formatter

### Machine Learning
* [ipykernel](https://pypi.org/project/ipykernel/) - IPython kernel for Jupyter

# Python

- Variable names use snake_case
  - snake_case_is_standard_for_multi-word_variable_names
  - for numbers, too: 1_000_000
- List
  - can store elements of any data type
  - order is preserved, can access elements by their index
  - mutable
```py
foo_list = [1, 2, 3, 'example', 3.132, [4, 5, 6]]
```
- Tuple
```py
foo_tuple = (1, 2, 3, 'example', 3.132, (4, 5, 6))
```
  - immutable List
- Set
  - unordered, cannot be indexed
  - unique elements (removes duplicates)
  - mutable
```py
foo_set = {1, 2, 3, 'example', 3.132, (4, 5, 6)}
```
- Dictionary
  - unordered, but can access values by their keys
  - key-value pairs - immutable keys (strings, numbers, or tuples), values can be any type
  - mutable
```py
foo_dict = {'apple': 1, 'banana': 2, 'orange': 3}
```
- Some useful functions
```py
any() # check for a single `True` value, returns boolean
all() # checks for all `True` values, returns boolean
```
- Formatting strings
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
- Classes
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