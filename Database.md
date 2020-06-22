The database for all of the GTFS data is stored in a file called ```google_transit_oc_ottawa.DB``` in the backend directory. (This file is not in the GitHub because it is about a gig.)

The database is just an import of all the CVS files given at the [OC Transpo developer page](https://www.octranspo.com/en/plan-your-trip/travel-tools/developers/) imported using DBReader.

## Database Queries

To query the database, we provide a backend which exposes the following endpoints:
You must send GET request with some arguments. 

### The **transit database** endpoints are:

**/stops**

This endpoint will:  
- without input, send all of the stop data  
- with `route_id` parameter given: send all data about all stops on that route  
- with `stop_id` parameter given: send all data about that stop  
- if both are given, it will just send it as it would for route_id  
- with `distance` given, it will look for the keys `lon` and `lat` in the input JSON and return all stops within `distance` (in decimal degrees) from the given location.

**/time**

This endpoint will:  
- without input, send pertinent data about all of the stop_times  
- with `stop_id` given as input: send _pertinent_ data about all of the stop_times at that stop  
*_pertinent_ = ```route_id, route_short_name, route_type, trip_id, trip_headsign, stop_name, arrival_time, stop_sequence, direction_id```

**/shapes**

This query will:  
- without input, send all shape data (WARNING THIS IS ALOT OF DATA)  
- with `trip_id` given as input: send the shape data for that trip  
- with `get_shape_id` added with trip_id: send only the shape_id for the trip (in case the shape is cached) 

### The **user database** endpoints are:  

**/adduser**

This query will:
- without a key and a user_id, return an error.  
- with a user_id and key, add the user to the database and return nothing:  

**/addfavorite**

This query will:
- without a key and a user_id, type and id, return an error.  
``type = 0`` is stops  
``type = 1`` is routes  
``id`` should be equal to the data that should be added, whether it be a route_id or a stop_id
- with all of this, add the data to the correct favourite table, return 200.  

**/favorites**  

This query will:
- without a key, type and user_id, return an error.  
- with all of the above, will send all the user's favourites depending on the type:  
``type = 0`` is stops  
``type = 1`` is routes  