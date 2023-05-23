# GetChats

## Objectives for the program
  - Retrieve requested data ---- interact with the OpenAI platform through API calls.
  - Transform the retrieved data.
  - Temporarily store retrieved data.
  - Import retrieved data into the new platform.
  - Accept input from a user interface. 

## Program flow
> Browser/Platform --API--> `GETCHATS` --Transform--> Storage (temporary/permanent) --Import--> New Platform
>
> (UI <--API/DB query-- `GETCHATS`)

## Relevant Resources
#### APIs
  - [OpenAI Cookbook](https://github.com/openai/openai-cookbook/)
  - [OpenAI API Reference](https://platform.openai.com/docs/api-reference)

#### Database
- Temporary
  - [SQLite Reference](https://www.sqlite.org/docs.html)
- Permanent
  - [PostgreSQL Reference](https://www.postgresql.org/docs/)

#### Testing
- [pytest](https://docs.pytest.org/en/7.1.x/contents.html) 
- [unittest.mock](https://docs.python.org/3/library/unittest.mock.html)
- [coverage.py](https://pypi.org/project/coverage/)

## Deployment
_TBD_.

## Questions?
If you have questions, or anything you'd like to share, be sure to create a PR/Issue!

## Licensing
This project is licensed with an [MIT license](https://github.com/bit-bangin/GetChats/blob/d98514088b228e5c6fa45bede8b47f0adbaea91a/LICENSE). 