The database for all of the GTFS data is stored in a file called ```google_transit_oc_ottawa.DB``` in the backend directory. (This file is not in the GitHub because it is about a gig.)

The database is just an import of all the CVS files given at the [OC Transpo developer page](https://www.octranspo.com/en/plan-your-trip/travel-tools/developers/) imported using DBReader.

## Database Queries

When querying the database, you must you the GET method sending a raw JSON file as inputs (some queries do not need input data). 

The queries are:

**/stops**

This query will:  
without input, send all of the stop data  
with route_id given as input: send all data about all stops on that route  
with stop_id given as input: send all data about that stop  
if both are given, it will just send it as it would for route_id  
with distance given, it will look for lon and lat in the input JSON and return all stops within a distance (in decimal degrees) from the given inputs.

**/time**

This query will:  
without input, send pertinent data about all of the stop_times  
with stop_id given as input: send _pertinent_ data about all of the stop_times at that stop  
*_pertinent_ = ```route_id, route_short_name, route_type, trip_id, trip_headsign, stop_name, arrival_time, stop_sequence, direction_id```

**/shapes**

This query will:  
without input, send all shape data (WARNING THIS IS ALOT OF DATA)  
with trip_id given as input: send the shape data for that trip  
with get_shape_id added with trip_id: send only the shape_id for the trip (in case the shape is cashed)  