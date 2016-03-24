###https://swapi.co/

For Phase I of the project, static contents were used to display the three models. To scrape the data, the application sends multiple GET requests to [Star Wars API](https://swapi.co/) in order to GET three people, species and planets. Using the JSON objects that we receive from the [API](https://swapi.co/), we statically populate the tables in the three tabs.

###GET REQUEST People from the Star Wars API
`/people`  
We scraped three people data from the [Star Wars API](https://swapi.co/) using ids of 1, 2, 3.  

* **Luke Skywalker**  
We received the following JSON response...  
```
{
                'edited': '2014-12-20T21:17:56.891000Z',
                'hair_color': 'blond',
                'id': 1,
                'species': ['http://www.swapi.co/api/species/1/'],
                'gender': 'male',
                'created': '2014-12-09T13:50:51.644000Z',
                'height': '172',
                'skin_color': 'fair',
                'url': 'http://www.swapi.co/api/people/1/',
                'birth_year': '19BBY',
                'name': 'Luke Skywalker',
                'eye_color': 'blue',
                'starships': 
                    ['http://www.swapi.co/api/starships/12/', 'http://www.swapi.co/api/starships/22/'],
                'vehicles': 
                    ['http://www.swapi.co/api/vehicles/14/', 'http://www.swapi.co/api/vehicles/30/'],
                'homeworld': 'http://www.swapi.co/api/planets/1/',
                'mass': '77',
                'films': 
                    ['http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/', 'http://www.swapi.co/api/films/7/']
 }
```

* **C-3PO**  
We received the following JSON response...  
```
{
                'edited': '2014-12-20T21:17:50.309000Z',
                'hair_color': 'n/a',
                'id': 2,
                'species': ['http://www.swapi.co/api/species/2/'],
                'gender': 'n/a',
                'created': '2014-12-10T15:10:51.357000Z',
                'height': '167',
                'skin_color': 'gold',
                'url': 'http://www.swapi.co/api/people/2/',
                'birth_year': '112BBY',
                'name': 'C-3PO',
                'eye_color': 'yellow',
                'starships': [],
                'vehicles': [],
                'homeworld': 'http://www.swapi.co/api/planets/1/',
                'mass': '75',
                'films': 
                    ['http://www.swapi.co/api/films/5/', 'http://www.swapi.co/api/films/4/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/']
}
```

* **33BBY**  
```
{
                'edited': '2014-12-20T21:17:50.311000Z',
                'hair_color': 'n/a',
                'id': 3,
                'species': ['http://www.swapi.co/api/species/2/'],
                'gender': 'n/a',
                'created': '2014-12-10T15:11:50.376000Z',
                'height': '96',
                'skin_color': 'white, blue',
                'url': 'http://www.swapi.co/api/people/3/',
                'birth_year': '33BBY',
                'name': 'R2-D2',
                'eye_color': 'red',
                'starships': [],
                'vehicles': [],
                'homeworld': 'http://www.swapi.co/api/planets/8/',
                'mass': '32',
                'films': 
                    ['http://www.swapi.co/api/films/5/', 'http://www.swapi.co/api/films/4/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/', 'http://www.swapi.co/api/films/7/']
}
```  

###GET REQUEST Species from the Star Wars API
`/species`  
We scraped three species data from the [Star Wars API](https://swapi.co/) using ids of 1, 2, 3.  


###GET REQUEST Planets from the Star Wars API
`/planets`  
We scraped three planets data from the [Star Wars API](https://swapi.co/) using ids of 1, 2, 3.  
```  
{
                'population': '200000',
                'residents':
                    ['http://www.swapi.co/api/people/1/', 'http://www.swapi.co/api/people/2/', 'http://www.swapi.co/api/people/4/', 'http://www.swapi.co/api/people/6/', 'http://www.swapi.co/api/people/7/', 'http://www.swapi.co/api/people/8/', 'http://www.swapi.co/api/people/9/', 'http://www.swapi.co/api/people/11/', 'http://www.swapi.co/api/people/43/', 'http://www.swapi.co/api/people/62/'],
                'id': 1,
                'created': '2014-12-09T13:50:49.641000Z',
                'edited': '2014-12-21T20:48:04.175778Z',
                'url': 'http://www.swapi.co/api/planets/1/',
                'name': 'Tatooine',
                'surface_water': '1',
                'rotation_period': '23',
                'orbital_period': '304',
                'climate': 'arid',
                'terrain': 'desert',
                'gravity': '1 standard',
                'diameter': '10465',
                'films': 
                    ['http://www.swapi.co/api/films/5/', 'http://www.swapi.co/api/films/4/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/1/']
}
```  
