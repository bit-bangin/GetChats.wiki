## Program Architecture

### **Main** `main.py`
* File.
* The entry point from which other elements of the program will be coordinated. 
* It should contain minimal logic, instead using functions from other modules to control the flow of the program.

***

### **API Interaction** `api_interaction.py`
_Module facilitating API interaction._

* `get_data_from_api()`
  * Makes a GET request to the API to retrieve data. 
  * Returns response data parsed into Python data structures. 

* `send_data_to_api(data)`
  * Sends data to the API.
  * Takes as input Python data structures, and converts them to the appropriate format (JSON).
  * Makes a POST/PUT request to the API.
       
* `get_data_from_api()`
  * Makes a GET request to the API to retrieve data.
  * Returns the response data parsed into Python data structures.

***

### Data Transformation `data_transformation.py`
_Module transforms the data between formats. Contains functions for extracting necessary information, restructuring the data._

* `transform_api_data_to_db_format(api_data)` 
  * Transforms data from the format returned by the API to the format required by storage.

* `transform_db_data_to_platform_format(db_data)`
  * Transforms data from temp database format to the format required by storage API.

***

### Data Storage `data_storage.py` 
_Module interacts with SQLite database._

* `insert_data_into_db(data)` 
  * Takes data in your database format.
  * Inserts it into the SQLite database.

* `get_data_from_db()` 
  * Retrieves data from the SQLite database and returns it in your database format.

* `initialize_db()` 
  * Creates the SQLite database and tables if they don't exist. 
  * Called from `main.py` when the program starts.

***

### Platform Importation `platform_importation.py`
_More to come._

***

### User Interface `ui.py` 
_Interacts with the user. The module handles components of the UI_

* `display_data(data)` 
  * Displays data to the user in a readable format.

* `get_user_input()`
  * Prompts the user for input and returns it.

* `display_error(message)`
  * Displays an error message to the user.

### Tests 
_Directory, contains unit tests for each module._
* Not a single module - rather a collection of test cases for each of the modules. 
* Each module should have a corresponding test file in the tests directory, containing unit tests for each function in the module.