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
- `pipenv install camelcase` - install 'camelcase' from pypi, add it to Pipfile
- `pipenv uninstall camelcase` - unintsall 'camelcase'
- `pipenv install nose --dev` - install 'nose' as dev package
- `pipenv install -r ./requirements.txt` - install all packages from 'requirements.txt'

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

# FastAPI

### Internal Tooling
- [ASGI](https://asgi.readthedocs.io/en/latest/)
- [uvicorn](https://www.uvicorn.org/) - ASGI web server for Python
- [Starlette](https://www.starlette.io/) - ASGI framework

### Development
- `uvicorn main:app --reload` - start in dev mode

### Types
- Python [typing module](https://docs.python.org/3/library/typing.html) - support for type hints (a/k/a type annotations)
  - mypy type hints [cheat sheet](https://mypy.readthedocs.io/en/latest/cheat_sheet_py3.html)
  - [Python Types Intro](https://fastapi.tiangolo.com/python-types/)
```py
# Python 3.10 and up: union of types
def say_hi(name: str | None):
    print(f"Hey {name}!")

# and for instances of a class
class Person:
    def __init__(self, name: str):
        self.name = name


def get_person_name(one_person: Person):
    return one_person.name
```
- pydantic type validation - [docs](https://docs.pydantic.dev/latest/), [package](https://pypi.org/project/pydantic/), [repo](https://github.com/pydantic/pydantic)
```py
from datetime import datetime

from pydantic import BaseModel


class User(BaseModel):
    id: int
    name = "John Doe"
    signup_ts: datetime | None = None
    friends: list[int] = []


external_data = {
    "id": "123",
    "signup_ts": "2017-06-01 12:22",
    "friends": [1, "2", b"3"],
}
user = User(**external_data)
print(user)
# > User id=123 name='John Doe' signup_ts=datetime.datetime(2017, 6, 1, 12, 22) friends=[1, 2, 3]
print(user.id)
# > 123
```
- Annotated types
```py
from typing import Annotated


def say_hello(name: Annotated[str, "this is just metadata"]) -> str:
    return f"Hello {name}"
```

### Package Pairings
- [mypy](https://mypy.readthedocs.io/en/latest/index.html) - static type checker
- SQLModel - database connector and ...
- Alembic(?) - DB migrations
- ODMantic - NoSQL ODM

### Production
- https://fastapi.tiangolo.com/deployment/docker/

### OpenAPI spec --> docs + code gen
- [OpenAPI spec](https://github.com/OAI/OpenAPI-Specification)
- `/openapi.json` - spec file
- `/docs` - standard docs
- `/redoc` - ReDoc style docs
- code gen tooling?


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