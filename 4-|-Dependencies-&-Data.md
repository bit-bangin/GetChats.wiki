## Dependencies
- `requests` for making HTTP requests to the API.
- `sqlite3` for interaction with SQLite databases.

## Data Structures

- Dictionaries to represent individual chat messages (easily converted to/from JSON).
- Lists of dictionaries could be used to represent collections of messages.

## Data Flow
- Use the `requests` library to send HTTP requests to the API and receive the responses.
- Parse the JSON response into Python dictionaries using the `.json()` method provided by `requests` library.
- _As required_, extract the relevant information from dictionaries and create new dictionaries with the desired structure. **Data transformation**.
- Using `sqlite3`, insert these dictionaries into SQLite database. 
  * DB schema to match structure of transformed data.
- Retrieve the data from the SQLite database, (perform additional required transformations in preparation), and then send it to platform API.