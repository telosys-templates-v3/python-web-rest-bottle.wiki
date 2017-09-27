# REST backend with Python and Bottle 

This template is used by [Telosys](http://telosys.org/) to generate a Python Restful API.

The generated code is organized as follows : 
* A set of methods defining a "REST resource" for each entity of the model
* A global set of methods "common_resource.py"
* A launcher "app.py"

## Requirements : 

* Python 3.x
* Bottle 0.12 ( must be installed with 'pip' )
* SQLAlchemy 1.2 ( must be installed with 'pip' )
* Unittest ( must be installed with 'pip' )

## Getting started

### 1. Install Python

### 2. Generate your code with the current bundle

* Define the variables REST_URL_ROOT and REST_API_ROOT in telosys-tools.cfg 

  for example : `REST_URL_ROOT=http://localhost:3000`,  `REST_API_ROOT=/api/v1`

* Download the bundle containing the templates

* Generate the code with Telosys

### 3. Install Bottle, SQLAlchemy and Unittest

### 4. Configure the project with your database

* If you have not already a database : 
  run`python create_database.py` to get an SQLite database based on your model. It will be named `database.sqlite`.

* If you have your proper database : 
  change the `database_file` in commons/config.py with the URL of your database.
 
  You can also change in the same file the value of `database_url` with the type of your database:  sqlite, postgresql, mysql, oracle, mssql 

  Here is the syntax :
  `dialect+driver://username:password@host:port/database`
  See [this](http://docs.sqlalchemy.org/en/latest/core/engines.html) for further information

### 5. Launch the unit tests

If you want to check your application before used it, you can launch the unit tests

* Initialize your database with values for unit testing
Run : `python init_database.py`

* Launch the unit tests of all the tables 
Run : `python run_tests.py`

### 6. Run the generated application
To launch the backed server use the following command :  
$ python app.py


That's it !
