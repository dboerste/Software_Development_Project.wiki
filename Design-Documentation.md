# Component Diagram:
The Trip Planner is made up of four main parts: a user interface, a planner backend, a trip database, and two external APIs.

### User Interface: 
> A web or mobile app where users log in, set preferences, and build trips. It talks to the backend through two interfaces: Login and Trips.

***

### Planner Backend: 
> The core of the system, split into four internal services:
* Account Manager 
  * handles login and saved user preferences.
* Trip Manager 
  * handles trips and the events a user has chosen for them.
* Event Search Service 
  * finds nearby events. It gets its data from the Ticketmaster API through the Event Data interface.
* Filter and Ranking 
  * narrows and orders events by price, intensity, and distance. It gets travel distances from Google Maps through the Distances interface.

***

### Trip Database:
> The backend reads and writes it through a Data Access interface.
Stores the following: 
1. Users
2. Trips 
3. Events

***

### External APIs: 
> Both are third-party services the backend depends on but doesn’t control.
1. Ticketmaster supplies event listings
2. Google Maps supplies distance information.

***
### Component Diagram Image
 
<img width="833" height="576" alt="Component Diagram" src="https://github.com/user-attachments/assets/d095fedd-265b-4260-9c92-111cc560ba60" />


# Class Diagram
The class diagram shows the main objects in the system and how they relate.

### User 
> represents a person with an account. 

Its attributes are:
1. UserID
2. Name
3. Email
4. Password

It has login() and SavePreferences() methods. A User plans Trips.

***

### Trip 
> represents one planned trip
 
Its attributes are:
1. tripID
2. Destination
3. StartDate
4. EndDate

It uses AddEvent() and RemoveEvent() to manage which events are on the itinerary. A Trip includes Events.

***

### Event
> the base class for any activity a user can add to a trip.
 
Its attributes are:
1. eventID
2. Name
3. Price
4. Intensity
5. Location, 

plus GetDistance() and GetDetails(). It has two subclasses:

***

### Outdoor Event 
adds WeatherDependent, venuename, CheckWeather(), and CheckAvailability() 

since outdoor plans can depend on conditions.

***

### Indoor Event adds venuename and has CheckAvailability().

***

### Event Filter 
> lets users narrow down events. 

It stores 
1. MaxPrice
2. MinPrice
3. Intensity
4. MaxDistance
It uses applyFilters() and sortby() to filter the list of Events.

***

### How they interact: 
A User plans one or more Trips, a Trip includes multiple Events, and Outdoor and Indoor Events inherit shared behavior from Event. The Event Filter works on Events to help the user choose what goes into a trip.

***
### Class Diagram Image
<img width="833" height="766" alt="Class Diagram" src="https://github.com/user-attachments/assets/a0f39ede-8249-4556-b3ac-c9a2cb767f66" />


***

# Home Page Preview
<img width="1366" height="768" alt="Travelog (1)" src="https://github.com/user-attachments/assets/67465a01-f9a1-4d26-9b5b-979a237bb02e" />
