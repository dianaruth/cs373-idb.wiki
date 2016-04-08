Since _Return of the API_'s database and back-end functionalities are now set up, unit testing is necessary. We have written several functions to interact and manipulate with our database using our models and implemented our own RESTful API.  
### Models
Instead of connecting to our MySQL database on the docker container, we have decided to test our models on a local storage (testing) SQLite. We set the SQLAlchemy URI to `sqlite:////tmp/swewars_test.db`.  Using Python's flask.ext.testing module, we set up the database for use with create_app, setUp and tearDown functions. Once the database is set up through this initial stage, the database will reset itself to how it is after setUp after each test function call. For testing the People, Planets and Species models, we run dummy operations to the SQLite database and ensure that read/write works correctly using our models.py. For example:  
`person1 = People(name="Luke Skywalker", gender="male", birth_year="19BBY",
                         height="172", mass="77", hair_color="blond", eye_color="blue", description=" ", image=" ",
                         homeworld=" ", skin_color=" ", species=" ")`  
`db.session.add(person1)`  
`db.session.commit()`  
will insert a People model into the SQLite database. Now we can read the inserted model or write more models into the database.  
### RESTful API
Within the same tests.py file, we also tested our own implemented RESTful API which sends GET requests to our MySQL database. Since we do not want to alter the production database, we also used the local storage SQLite database to fully populate our tables scraping from a JSON file within our project. Once the database's tables are populated, we can now call our RESTful API located in app.py. When we make our API calls, however, since we receive a TestResponse Object (the API calls jsonify before returning), we checked to see if we received "404" or a "200 OK" for success. If we receive a "200 OK" we know that the correct JSON is being returned after each request. If we receive a "404" or a NoneType error, we know that we provided the wrong id (we call it 'path' in our API implementation) or there's an error when trying to reach our server.  
For example:  
'@app.route("/get_person/<path>")
def get_person_data(path):
    """
    Calls the Star Wars API (www.swapi.com) to obtain information on the person with id "path"
    Returns data about the person in the form of a JSON object
    """
    
    person = People.query.get(path)
    json_person = person.serialize

    return jsonify({"person": json_person})'  