###https://swapi.co/
For Phase I of the project, static contents were used to display the three models. To scrape the data, the application sends multiple GET requests to Star Wars API in order to GET three people, species and planets. Using the JSON objects that we receive from the API, we statically populate the tables in the three tabs.

Now, for Phase II of the project, we transitioned from having static content to dynamic content. To scrape the data, we initially send GET requests to [Star Wars API](https://swapi.co/) in order to get all People, all Planets, and all Species. (The exact calls are: /get_people_data , /get_species_data , /get_planets_data) Using the JSON objects that we receive from the [API](https://swapi.co/), we dynamically populate the tables in the three tabs. We then send a GET request when we want to get an individual person, species, or planet's data using /get_person/{personID} , /get_s/{speciesID} , and /get_planet/{planetID}. 

###GET REQUEST People from the Star Wars API
`/get_people_data`  
Requests data on all People from SWAPI. Returns a list of dictionaries with all People and all of their attributes.

`/get_person/{personID}`  One Person  
Requests data on an individual person in SWAPI described by personID and adds a description pulled manually from Wookieepedia. Also includes the ID for the person's homeworld and species.
  
Sample '/get_person/{personID}' calls are shown below:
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

* **R2-D2**  
We received the following JSON response...  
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
`/get_species`  
Requests data on all of the species in SWAPI and adds a description pulled manually from Wookieepedia. Also includes the IDs for each species' homeworld and people. Returns a list of dictionaries with all Species and all of their attributes. 

`/get_s/{speciesID}` One Specie  
Requests data on an individual species in SWAPI described by speciesID and adds a description pulled manually from Wookieepedia. Also includes the IDs for each species' homeworld and people.

Sample '/get_s/{speciesID}' calls are shown below:  
* **Human**  
We received the following JSON response...  
```  
{
                'classification': 'mammal',
                'hair_colors': 'blonde, brown, black, red',
                'eye_colors': 'brown, blue, green, hazel, grey, amber',
                'id': 1,
                'created': '2014-12-10T13:52:11.567000Z',
                'language': 'Galactic Basic',
                'url': 'http://www.swapi.co/api/species/1/',
                'edited': '2015-04-17T06:59:55.850671Z',
                'films': 
                    ['http://www.swapi.co/api/films/7/', 'http://www.swapi.co/api/films/5/', 'http://www.swapi.co/api/films/4/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/'],
                'name': 'Human',
                'designation': 'sentient',
                'average_height': '180',
                'homeworld': 'http://www.swapi.co/api/planets/9/',
                'skin_colors': 'caucasian, black, asian, hispanic',
                'people': 
                    ['http://www.swapi.co/api/people/1/', 'http://www.swapi.co/api/people/4/', 'http://www.swapi.co/api/people/5/', 'http://www.swapi.co/api/people/6/', 'http://www.swapi.co/api/people/7/', 'http://www.swapi.co/api/people/9/', 'http://www.swapi.co/api/people/10/', 'http://www.swapi.co/api/people/11/', 'http://www.swapi.co/api/people/12/', 'http://www.swapi.co/api/people/14/', 'http://www.swapi.co/api/people/18/', 'http://www.swapi.co/api/people/19/', 'http://www.swapi.co/api/people/21/', 'http://www.swapi.co/api/people/22/', 'http://www.swapi.co/api/people/25/', 'http://www.swapi.co/api/people/26/', 'http://www.swapi.co/api/people/28/', 'http://www.swapi.co/api/people/29/', 'http://www.swapi.co/api/people/32/', 'http://www.swapi.co/api/people/34/', 'http://www.swapi.co/api/people/35/', 'http://www.swapi.co/api/people/43/', 'http://www.swapi.co/api/people/51/', 'http://www.swapi.co/api/people/60/', 'http://www.swapi.co/api/people/61/', 'http://www.swapi.co/api/people/62/', 'http://www.swapi.co/api/people/66/', 'http://www.swapi.co/api/people/67/', 'http://www.swapi.co/api/people/68/', 'http://www.swapi.co/api/people/69/', 'http://www.swapi.co/api/people/74/', 'http://www.swapi.co/api/people/81/', 'http://www.swapi.co/api/people/84/', 'http://www.swapi.co/api/people/85/', 'http://www.swapi.co/api/people/86/'],
                'average_lifespan': '120'
            }
```  

* **Droid**  
We received the following JSON response...  
```  
{
                'classification': 'artificial',
                'hair_colors': 'n/a',
                'eye_colors': 'n/a',
                'id': 2,
                'created': '2014-12-10T15:16:16.259000Z',
                'language': 'n/a',
                'url': 'http://www.swapi.co/api/species/2/',
                'edited': '2015-04-17T06:59:43.869528Z',
                'films': 
                    ['http://www.swapi.co/api/films/7/', 'http://www.swapi.co/api/films/5/', 'http://www.swapi.co/api/films/4/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/'],
                'name': 'Droid',
                'designation': 'sentient',
                'average_height': 'n/a',
                'homeworld': None,
                'skin_colors': 'n/a',
                'people': 
                    ['http://www.swapi.co/api/people/2/', 'http://www.swapi.co/api/people/3/', 'http://www.swapi.co/api/people/8/', 'http://www.swapi.co/api/people/23/', 'http://www.swapi.co/api/people/87/'],
                'average_lifespan': 'indefinite'
            }
```  

* **Wookiee**  
We received the following JSON response...  
```  
{
                'classification': 'mammal',
                'hair_colors': 'black, brown',
                'eye_colors': 'blue, green, yellow, brown, golden, red',
                'id': 3,
                'created': '2014-12-10T16:44:31.486000Z',
                'language': 'Shyriiwook',
                'url': 'http://www.swapi.co/api/species/3/',
                'edited': '2015-01-30T21:23:03.074598Z',
                'films': 
                    ['http://www.swapi.co/api/films/7/', 'http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/3/', 'http://www.swapi.co/api/films/2/', 'http://www.swapi.co/api/films/1/'],
                'name': 'Wookiee',
                'designation': 'sentient',
                'average_height': '210',
                'homeworld': 'http://www.swapi.co/api/planets/14/',
                'skin_colors': 'gray',
                'people': 
                    ['http://www.swapi.co/api/people/13/', 'http://www.swapi.co/api/people/80/'],
                'average_lifespan': '400'
            }
```  


###GET REQUEST Planets from the Star Wars API
`/get_planets`  
Requests data on all of the planets in SWAPI and adds a description pulled manually from Wookieepedia. Also includes the IDs for each planet's residents. Returns a list of dictionaries with all Planets and all of their attributes. 

`/get_planet/{planetID}` One Planet  
Requests data on an individiual planet in SWAPI described by planetID and adds a description pulled manually from Wookieepedia. Also includes the IDs for the planet's residents.  

Sample '/get_planet/{planetID}' calls are shown below:  
* **Tatooine**  
We received the following JSON response...  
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

* **Alderaan**
We received the following JSON response...  
```  
{
                'population': '2000000000',
                'residents':
                    ['http://www.swapi.co/api/people/5/', 'http://www.swapi.co/api/people/68/', 'http://www.swapi.co/api/people/81/'],
                'id': 2,
                'created': '2014-12-10T11:35:48.479000Z',
                'edited': '2014-12-20T20:58:18.420000Z',
                'url': 'http://www.swapi.co/api/planets/2/',
                'name': 'Alderaan',
                'surface_water': '40',
                'rotation_period': '24',
                'orbital_period': '364',
                'climate': 'temperate',
                'terrain': 'grasslands, mountains',
                'gravity': '1 standard',
                'diameter': '12500',
                'films': 
                    ['http://www.swapi.co/api/films/6/', 'http://www.swapi.co/api/films/1/']
            }
```  

* **Yavin IV**  
We received the following JSON response...  
```  
{
                'population': '1000',
                'residents': [],
                'id': 3,
                'created': '2014-12-10T11:37:19.144000Z',
                'edited': '2014-12-20T20:58:18.421000Z',
                'url': 'http://www.swapi.co/api/planets/3/',
                'name': 'Yavin IV',
                'surface_water': '8',
                'rotation_period': '24',
                'orbital_period': '4818',
                'climate': 'temperate, tropical',
                'terrain': 'jungle, rainforests',
                'gravity': '1 standard',
                'diameter': '10200',
                'films': 
                    ['http://www.swapi.co/api/films/1/']
            }
```  