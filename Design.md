##<a name='Database'></a>Database Design
Tables
We have three tables that we use to populate the data in our website; People, Species, Planets. All the data was created by running a script named 'create_db.py'. We run the script by running the command create_db in app.py. Once run, all the data from the json files in the app directory will be stored in our database. If you need to change or repopulate the data be sure you first call the drop_db command in app.py. This we drop all the tables and their schemas. If you try to change the database schema before dropping the tables you will get an arguement error when adding to the tables. Image column are Strings containing the url to image location and description columns are text variables to store large amounts of text. Be sure to convert description variables into strings when converting to json. All serialize functions in models currently cast text to String objects for you, so do not change that. 

###People
| Field       | Type         | Null | Key | Default | Extra          |
|-------------|--------------|------|-----|---------|----------------|
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| name        | varchar(256) | YES  |     | NULL    |                |
| gender      | varchar(256) | YES  |     | NULL    |                |
| birth_year  | varchar(256) | YES  |     | NULL    |                |
| height      | varchar(256) | YES  |     | NULL    |                |
| mass        | varchar(256) | YES  |     | NULL    |                |
| hair_color  | varchar(256) | YES  |     | NULL    |                |
| eye_color   | varchar(256) | YES  |     | NULL    |                |
| description | text         | YES  |     | NULL    |                |
| image       | varchar(256) | YES  |     | NULL    |                |
| homeworld   | varchar(256) | YES  |     | NULL    |                |
| skin_color  | varchar(256) | YES  |     | NULL    |                |
| species     | varchar(256) | YES  |     | NULL    |                |

People table is the largest populated table uses the key variables to interconnect with both planets and species. The connection between people and planets are the keys homeworld and name. So to get the planet infomation from a specic person you would query under the condition where people.homeworld is equal to planet.name. The connection between people and species is the species column in people and the name column in species. So to get the species information from a person you would query under the condition where people.species is equal to species.name.


###Species
| Field            | Type         | Null | Key | Default | Extra          |
|------------------|--------------|------|-----|---------|----------------|
| id               | int(11)      | NO   | PRI | NULL    | auto_increment |
| name             | varchar(256) | YES  |     | NULL    |                |
| classification   | varchar(256) | YES  |     | NULL    |                |
| average_height   | varchar(256) | YES  |     | NULL    |                |
| average_lifespan | varchar(256) | YES  |     | NULL    |                |
| language         | varchar(256) | YES  |     | NULL    |                |
| description      | text         | YES  |     | NULL    |                |
| image            | varchar(256) | YES  |     | NULL    |                |
| homeworld        | varchar(256) | YES  |     | NULL    |                |

Species table only has one direct connection to another table. The homeworld column in Species matches the name column in Planets. So if you wanted to get information of a planet with only the species, you query under the condition where species.homeworld is equal to planets.name. If you want to get the list of people from a species the only way to make the connection is through the peoples table. The query you would run is select * from people where species = species.name. 

###Planets
| Field       | Type         | Null | Key | Default | Extra          |
|-------------|--------------|------|-----|---------|----------------|
| id          | int(11)      | NO   | PRI | NULL    | auto_increment |
| name        | varchar(256) | YES  |     | NULL    |                |
| climate     | varchar(256) | YES  |     | NULL    |                |
| gravity     | varchar(256) | YES  |     | NULL    |                |
| terrain     | varchar(256) | YES  |     | NULL    |                |
| population  | varchar(256) | YES  |     | NULL    |                |
| description | text         | YES  |     | NULL    |                |
| image       | varchar(256) | YES  |     | NULL    |                |

Planets is our smallest table with 7 variables. This table does not have a direct connection to either people or species in any of their columns. This is because the relationship between planets and people as well as planets and species can be one to many. To get the people from a planet you use the name column in planet and the homeworld column in people. So the query you would run would be select * from people where people.homeworld = planet.name. This also goes for species, in order to get a list of species and their information through a planet you would have to query in the species column under the condition where species.homeworld = planet.name.  

___


##<a name='Flask'></a>Flask Models
Flask models present three categories of content: People, Species and Planets. The models represent how the data interacts with our database.  
  
Flask Models used for Return of the API:

| People | Species | Planets |
| ------ | ------- | ------- |
| id | id | id |
| name | name | name |
| height | rotation_period | classification |
| hair_color | diameter | designation |
| skin_color | climate | average_height |
| eye_color | gravity | skin_colors |
| birth_year | terrain | hair_colors |
| gender | surface_water | eye_colors |
| homeworld | population | average_lifespan |
| films | residents | homeworld |
| species | films | language |
| vehicles | url | people |
| starships |  | films |
| url |  | url |

##<a name='Back'></a>Back-end Design
###Summary  
For Phase 1 of the project, we are using Flask via a file called app.py to make calls to an external database called the Star Wars API (SWAPI) and return JSON objects for requested data. For each of people, planets, and species, app.py gets data from SWAPI for the first three items and adds a description hard-coded into app.py from Wookieepedia. It then returns a JSON object of the first three items with their data and descriptions. Additionally, app.py can return a JSON object for a specific person, planet, or species based on an ID passed into the call. These functions in app.py are called by Angular services so that the front end can serve the data. In the next phase, we will replace these calls with calls to our own database.

Now, for Phase 2, we are still using Flask via our app.py file, but we are able to retrieve and store data for all people, species, and planets instead of just 3 of each. First, to populate the tables, app.py gets data from SWAPI for every person, planet and species and stores the data in their respective json files (people.json, planets.json, and species.json). Next, we run scripts to populate our tables with the data within the JSON files. The populate operating can be done on any databases that we decide (Docker MySQL, local MySQ or SQLite local storage).
 
###Python  
For our main back-end language, we used Python 3.4.  

###Flask  
We used Flask for our Python web development framework.

###SQLAlchemy 
For our Flask SQL toolkit, we chose SQLAlchemy. Inactive at this phase. SQLAlchemy utilizes our Flask models (people, species, planets) to create MySQL database tables on the server. Refer to our [Flask Models above](Design#Flask) for detailed attributes of the database. SQLAlchemy is what treats our data as objects when we query.
 

###MySQL 
We chose MySQL for our relational database management system.

###[Star Wars API](http://swapi.co/)  
At Phase I of the project, we are sending GET Requests to the [Star Wars API](http://swapi.co/) for three people, species and planets. When we receive our JSON responses, we populate the data in the tables on the website.  

Now, in Phase II, we are sending GET Requests to the [Star Wars API](http://swapi.co/) for all people, species and planets. We save our json responses to populate the tables on the website.
___


## <a name='Front'></a>Front-end Design
The front end of the web application is constructed with AngularJS, a JavaScript framework created by Google. AngularJS is based on the model-view-controller design pattern.  
###app.js  
In app.js, each path is defined and given a partial HTML file to load in each case. Each partial has a controller associated with it. There is a table partial for people, planets, and species. There are detail partials for people, planets, and species as well. Finally, there is a partial for the about page.  
###services.js
* all items  
  * For each of people, planets, and species, there is an Angular service that gets all data for the respective model from the back end of the application in the form of a JSON object. The service then passes this JSON object to the respective controller for parsing.
* one item
  * For each of people, planets, and species, there is an Angular service that gets a specific JSON object from the back end based on an ID that is passed into the service call. The service then passes this JSON object to the respective controller for parsing.  
  * In Phase 2, we added services to get related models for each of our models based on the output of our API calls. We can get all people that live on a given planet, the native species for a given planet, what species a given person is, and so on. So we created an AngularJS service for each of these API calls so that we can pass the results back into our AngularJS controllers. Each service gets a requested model for a given model and returns the results, which will then be passed to its respective controller.

###controllers.js
* table controllers
  * There is a table controller for people, planets, and species. Each of these table controllers uses its respective service that returns all items so that all of the items can be viewed in the table. The table controllers store the field and order that the table should be sorted by so that the user can change the order of the table based on any of its fields. It also calls to its respective service to get all of the data for its model and stores it in the controller's scope, which is then displayed by the table partial.
* detail controllers
  * There is a detail controller for people, planets, and species. Each of these detail controllers uses its respective service that returns a specific JSON object describing the person, planet, or species to be displayed by the partial. The controller takes the data returned by the respective service and stores it in the scope so that the partial can display its data. There is also some hardcoded information stored into the scope because we are not using our own API yet. Then with this information, the detail partial displays the information stored in the scope by the detail controller.
  * 	For Phase 2, we adjusted each of the detail controllers to take two additional services to get the related models for the given model. For example, the person detail controller takes a service to get that person's planet and species. For each detail controller, the two services run and set the scope variables so that the related models can be loaded on the detail pages. The users can then click on those links and be taken to the related model's detail page.
* about
  * There is an about controller with hardcoded data about our team and our team's statistics. This makes it easy to change statistics so that the about page does not need to be constantly changed.

___


## <a name='Search'></a>Search Function
Our search function was required to produce both _AND_ & _OR_ results when given multiple words to search for. We were also expected to search every column in the database for potential matches. In the beginning, we struggled with finding a library or tool that was compatible with our back-end stack. Flask-WhooshAlchemy wouldn't work because it was never made compatible with Python3, which we clearly use. We also considered sqlalchemy_searchable but we use foreign keys in our models and searchable doesn't support them. Our last resort was to try a brute force approach using "like" clauses to search every model attribute. Luckily, (thanks to another group) we found a Python search engine library called Whoosh. We were able to get this implementation functioning following the documentation [here](https://whoosh.readthedocs.org/en/latest/). The great thing about Whoosh is that it does alot of the hard work for you, all you need to do is properly set up the _Index_, _Schema_, and _searcher_ objects. The Index object holds the location of the text that is going to be searched. The Schema objects parallels with our models to list fields that can then be indexed/searched and/or stored. We had to create a schema object for each of our models. Here is what our People schema looked like: 

    `class PeopleSchema(SchemaClass):`

    `id = ID(stored=True)`

    `name = KEYWORD(stored=True)`

    `gender = KEYWORD(stored=True)`

    `birth_year = KEYWORD(stored=True)`

    `height = KEYWORD(stored=True)`

    `mass = KEYWORD(stored=True)`

    `hair_color = KEYWORD(stored=True)`

    `eye_color = KEYWORD(stored=True)`

    `description = KEYWORD(stored=True)`

    `image = KEYWORD(stored=True)`

    `homeworld = KEYWORD(stored=True)`

    `skin_color = KEYWORD(stored=True)`

    `species = KEYWORD(stored=True)`

The Searcher object is what does the actual search through the index.  We used `with ix.searcher() as searcher:` to make sure the searcher is automatically closed when we're done with it. (Otherwise, we would have to close it explicitly) The Searcher's 'search()' method takes a Query object and returns a _Results_ object. The Results object, by default, only contains the first 10 matches unless otherwise set by changing the limit. We set 'limit=None' to get all results. Also by default, the _QueryParser_ joins clauses together with _AND_ so we had to add an _OR_ implementation in ourselves.


## <a name='Pagination'></a>Pagination
In order to add pagination functionality to our tables, we used a pre-made AngularJS pagination directive plugin written by Michael Bromley. This plugin was incredibly easy to download and use, and the GitHub repo had instructions and frequently asked questions if we ran into trouble. By simply including the directive's JS file and adding the directive to our tables and pagination, we were easily able to page through our tables even when the sorting order changed. We can also easily adjust the default page size, and this pagination directive will also come in handy when we add our search bar in the next phase.