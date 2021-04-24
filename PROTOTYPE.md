Welcome to the foodie-delight wiki!

For the project I am using the Yelp API 3.0

Since this is a web application where users can view different restaurants, delivery options and other places and the requirement of the project is to use a third-party API, I have decided to use Yelp's API for my project.

_**Search Criteria:**_
The Yelp API to search for different businesses has the following URL

https://api.yelp.com/v3/businesses/search

There are a bunch of parameter options to add to the query string. I have decided to go with "term" and "location". The "term" parameter is optional and the user can enter values like "restaurants", "delivery options" and so on. The user can also enter specific places like "Starbucks".

The parameter "location" is also used for queries. According to Yelp API documentation, value for this parameter is required if longitude and latitude of location is not provided. Since the web application doesn't ask the user for latitude and longitude, the location becomes a required parameter.

_**Summary Results:**_
Once the user has entered the name of the restaurant and the location, a bunch of results will be displayed to the user in a grid form. The search results not only displays what the user asked for, but also other options that somewhat match the user's query. If the user decides to keep the "term" parameter empty and just enters the location, then the user will displayed all the restaurants, delivery options for that particular location.

_**Details Results:**_
The user can select a particular restaurant or delivery option from the results page, this will take the user to a new page where further details will be displayed about the place. This includes the name of the restaurant, the price range, contact number, location among other details.

Example Query:

If the user decides to look for chipotle in Boston the query would look like follows:

https://api.yelp.com/v3/businesses/search?term=Chipotle&location=Boston

This is a GET request to the YELP API which will then return with all the chipotle's in Boston
