Since _Return of the API_'s database and back-end functionalities are now set up, unit testing is necessary. We have written several functions to interact and manipulate with our database using our models and implemented our own RESTful API.  
### Models
Instead of connecting to our MySQL database on the docker container, we have decided to test our models on a local storage (testing) SQLite. We set the SQLAlchemy URI to
`sqlite:////tmp/swewars_test.db`.  