# FastAPI

### Getting Started

- [FastAPI official tutorial](https://fastapi.tiangolo.com/tutorial/) - probably the best way to get started. The docs are amazing. 
- [How to Use FastAPI](https://www.youtube.com/watch?v=SORiTsvnU28) by ArjanCodes
- [FastAPI - The Complete Course](https://www.udemy.com/course/fastapi-the-complete-course/) - mediocre course, but plenty good to understand the basics

### Good Videos with FastAPI's creator, Sebastián Ramírez
- [SQLModel: The New ORM for FastAPI and Beyond](https://www.youtube.com/watch?v=BTCtKWpNoRI) by Sebastián Ramírez with Talk Python Podcast
- [FastAPI for Machine Learning: Live coding an ML web application](https://www.youtube.com/watch?v=_BZGtifh_gw) by Sebastián Ramírez a/k/a Tiangolo with Deeplearning.ai
  - [repo](https://github.com/FourthBrain/FastAPI-for-Machine-Learning-Live-Demo)
- [Build an AI app with FastAPI and Docker](https://www.youtube.com/watch?v=iqrS7Q174Ac) by Sebastián Ramírez with Patrick Loeber
  - [repo](https://github.com/patrickloeber/docker-fastapi-ml/tree/main)

### Internal Tooling
- [ASGI](https://asgi.readthedocs.io/en/latest/) - specification for async-capable interface between network protocol servers and Python applications
- [uvicorn](https://www.uvicorn.org/) - ASGI web server for Python
- [Starlette](https://www.starlette.io/) - ASGI framework
  - Test client: [HTTPX](https://www.python-httpx.org/) - HTTP client for Python
- [Pydantic](https://docs.pydantic.dev/latest/) - data validation framework (types framework)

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
- Pydantic type validation - [docs](https://docs.pydantic.dev/latest/), [package](https://pypi.org/project/pydantic/), [repo](https://github.com/pydantic/pydantic)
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

#### Dev Tools
- [mypy](https://mypy.readthedocs.io/en/latest/index.html) - static type checker

#### Database
- SQLModel - database connector and ...
- Alembic(?) - DB migrations
- ODMantic - NoSQL ODM

#### Testing
- [pytest](https://docs.pytest.org/)

#### Other
- [Celery](https://docs.celeryq.dev/en/stable/) - distributed task queue

### Production
- https://fastapi.tiangolo.com/deployment/docker/

### OpenAPI spec --> docs + code gen
- [OpenAPI spec](https://github.com/OAI/OpenAPI-Specification)
- [OpenAPI validator](https://validator.swagger.io/)
- `/openapi.json` - spec file
- `/docs` - standard docs
- `/redoc` - ReDoc style docs
- code gen tooling?

## Path params
```py
from fastapi import FastAPI
from pydantic import BaseModel


class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None


app = FastAPI()


# path params (e.g. item_id)
# query - singular types including unions (e.g. q and p)
## Note: Using Annotated is recommended instead of the default value in function parameters
# body - pydantic models (e.g. item)
@app.put("/items/{item_id}")
async def create_item(item_id: int, q: str | None = None, p: Annotated[str, Query()] = "rick", item: Item):
    result = {"item_id": item_id, **item.dict()}
    if q:
        result.update({"q": q})
    return result
```


