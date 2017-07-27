# MVP Tech stack

### Frontend:
- React
- Redux
- Materialize
- Local Storage
  localForage? (https://github.com/localForage/localForage)

### Backend:
- Node
- Express
- Node.js Client for Google Maps Services (https://github.com/googlemaps/google-maps-services-js)
- PostgreSQL? (not for MVP)

### 3rd Party APIs
- Google Directions API
  - https://developers.google.com/maps/documentation/directions/
  - https://developers.google.com/maps/documentation/directions/intro#DirectionsRequests

### API endpoints:
- /directions?origin=ORGIN&destination=DESTINATION&time=TIME&mode=TRANSIT_MODE
  - returns segmented directions (legs) with times for each
  - origin: defaults to user's location
  - destination: address
  - time: defaults to now
  - mode: driving, walking, bicycling, transit[departure_time || arrival_time]


# Research


## APIs we are still deciding on 

Relevant APIs for the Transit widget. 


### Google maps directions

https://developers.google.com/maps/

More specifically [Google Maps Directions API](https://developers.google.com/maps/documentation/directions/)

- directions with multiple transportation modes
- Travel times


### BART

https://www.bart.gov/schedules/developers/api

- Real time arrivals
- Real time estimates by platform, including direction and car length
- Station information


### 511.org API

http://511.org/developers/list/apis/

- traffic and transit alerts, advisories, and announcements

### Uber

https://developer.uber.com/

- Time and price estimates
- request a ride


## APIs we have decided to use 


## APIs we have decided to NOT use 


