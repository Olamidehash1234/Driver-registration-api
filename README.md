# Driver Registration API

A FastAPI service for registering drivers on a logistics platform and looking them up by ID or phone number, stored in MongoDB.

## Features

- `POST /driver/register` validates and stores a driver (Pydantic schemas)
- `GET /driver/{identifier}` and lookup by phone
- Async MongoDB access with Motor
- Interactive docs at `/docs`

## Tech stack

- Python
- FastAPI
- Pydantic v2
- MongoDB (Motor)
- Uvicorn

## Getting started

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
# set your MongoDB connection string in .env
uvicorn app.main:app --reload
```

## Project structure

```
app/
  main.py      FastAPI app
  routes.py    endpoints
  models.py    database models
  schemas.py   request/response schemas
  database.py  MongoDB connection
```

---

Built by [Olamide M. Adeola](https://olamideadeola.cv/) · [GitHub](https://github.com/Olamidehash1234)
