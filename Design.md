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
###Summary  
For Phase 1 of the project, we are using Flask via a file called app.py to make calls to an external database called the Star Wars API (SWAPI) and return JSON objects for requested data. For each of people, planets, and species, app.py gets data from SWAPI for the first three items and adds a description hard-coded into app.py from Wookieepedia. It then returns a JSON object of the first three items with their data and descriptions. Additionally, app.py can return a JSON object for a specific person, planet, or species based on an ID passed into the call. These functions in app.py are called by Angular services so that the front end can serve the data. In the next phase, we will replace these calls with calls to our own database.

Now, for Phase 2, we are still using Flask via our app.py file, but we are able to retrieve and store data for all people, species, and planets instead of just 3 of each. To populate the tables, app.py gets data from SWAPI for every person, planet and species and stores the tables in their respective json files (people.json, planets.json, and species.json).
 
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
The website will eventually have to implement a search capability. The present search bar is just for looks and performs no task.

When we do implement search, we will need to consider if we want to use an existing algorithm or tool or create our own. This will depend on what features we will want our search to have such as: include/exclude punctuation, comma seperated searches, keywords, etc.

## <a name='Pagination'></a>Pagination
	In order to add pagination functionality to our tables, we used a pre-made AngularJS pagination directive plugin written by Michael Bromley. This plugin was incredibly easy to download and use, and the GitHub repo had instructions and frequently asked questions if we ran into trouble. By simply including the directive's JS file and adding the directive to our tables and pagination, we were easily able to page through our tables even when the sorting order changed. We can also easily adjust the default page size, and this pagination directive will also come in handy when we add our search bar in the next phase.