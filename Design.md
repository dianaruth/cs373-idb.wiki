##<a name='Database'></a>Database Design
In Phase I of the project, database implementation is not required.

###In the future:
SQLAlchemy will utilize our Flask models (people, species, planets) to create MySQL database tables on the server. Refer to our [Flask Models below](Design#Flask) for detailed attributes of the database.

There will be a production and a testing database. The reasoning is to manipulate data in the testing database only during development to prevent corruption of the production database.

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
###Python  
For our main back-end language, we used Python 3.4.  

###Flask  
We used Flask for our Python web development framework.

###SQLAlchemy  (In the later phases)
For our Flask SQL toolkit, we chose SQLAlchemy. Inactive at this phase.  

###MySQL (In the later phases)  
We chose MySQL for our relational database management system. Inactive at this phase.

###[Star Wars API](http://swapi.co/)  
At Phase I of the project, we are sending GET Requests to the [Star Wars API](http://swapi.co/) for three people, species and planets. When we receive our JSON responses, we populate the data in the tables on the website.  


___


## <a name='Front'></a>Front-end Design

jamie
___


## <a name='Search'></a>Search Function
The website will eventually have to implement a search capability. The present search bar is just for looks and performs no task.

When we do implement search, we will need to consider if we want to use an existing algorithm or tool or create our own. This will depend on what features we will want our search to have such as: include/exclude punctuation, comma seperated searches, keywords, etc.