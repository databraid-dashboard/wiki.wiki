# TRANSIT

## Initial, top level user stories from Product Owner (Josh)

This widget will involve place-specific, real-time information and potentially many APIs

For a given time, location, and destination, users:

+ Should be able to see their **options for traveling** from the current location to the desired destination(s)

+ Should be notified of any **noteworthy conditions** such as traffic accidents or system delays

+ Should be informed of the **best option**

+ Should be given **notification when departure is needed** to utilize best option


## Refined user stories for MVP:

### Setup:

The user should be able to set the origin location (defaults to users's current location), which will be common for the destinations (that will be set up later).

The user should be able to enter a destination to be tracked in the widget. 

(Later): Filtering. The user should be able to set what travel options (ferry, bike, car, train) should not be included for later travel options. 

The user should be able to enter multiple destinations (with the same origin) to be tracked in the widget. 

### View:

The user should see a list of added destinations and their best options for travel. The travel option with the 'soonest' arrival time first.

Each destination should automatically update its view every few minutes.

In the view there should be an option for adding another destination.

### Optional/stretch/later:

Filtering. When entering a destination the user should be able to set - for that destination - what travel options should not be included. 

Uber. It should include the option of taking an UberX car. 

Alerts for delays. Delays because of traffic or for train delays, for example. 

Persisting state. In state are settings like 'origin' and 'destinations'. Persist it on server? - local storage? 

Active Search. Searching for destinations starts already while typing. 


## Top level pseudo code for 'event loop':

Preliminary. Has more than needed for MVP.

```
if time to update (every 1 to 5 minutes):
    for each destination in the list of destinations (configured in the dashboard):
        for each travel provider:
            find the next two options (from current time)
            add to a temp results list (not to be used yet) 
        add one car alternative
        add one bike alternative (unless time > maxReasonableBikeTime)
        sort temp list by how good the options are
        remove unwanted stuff based on user preferences 
        reduce temp list to have just top two options
```

# Developer Tasks

- Each, get a [Google API key](https://developers.google.com/maps/documentation/directions/get-api-key).

- Scaffold an Express server in the API GitHub repo. ('Hello world' endpoint response). 

- Scaffold a React app in the SPA GitHub repo. (Show 'Hello world' from server). 

- Setup Redux for the React App. 

- Server route '/api/v1/' to show list of available endpoints. 

- Server route '/api/v1/directions' setup.

- Set up [APIDocs](http://apidocjs.com/) for 

- Write function for Google API (NodeJS) fetch. Will need 'from', 'to', 'time'
