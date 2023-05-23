# GetChats

## Project Milestones
### Project Setup
   - Set up development environment.
   - Research APIs and platforms.
   - Choose database system - configure.

### API Interaction
   - Write functions to interact with the API (send requests, handle responses).
   - Test functions.

### Data Transformation
   - Write functions to transform the data between the API format, the database format, and the platform format.
   - Test functions. 

### Database Interaction
   - Write functions to insert data into and retrieve data from the database.
   - Test functions.

### Platform Importation
   - Write functions to import the transformed data into platform.
   - Test functions.

### User Interface
   - Implement UI.
   - Test the interface to ensure it provides a good user experience and handles errors gracefully.

### Integration Testing
   - Write and run tests that cover the entire program, from API interaction to platform importation.
   - Fix any bugs that are discovered during integration testing.

### Deployment
   - Prepare program for deployment (server, packaging for distribution, etc.)
   - Deploy program -- test live.

### Post-Deployment
   - Monitor the system for any issues.
   - Implement any needed maintenance or updates.

## Program Objectives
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