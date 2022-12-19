# Technologies & Technical Challenges
NYGHT is a MERN fullstack web application that utilizes a React frontend, Express and Nodejs for the backend, and MongoDB for the database. With the help of Google Maps API and the Nodemailer API, NYGHT will be able to display locations and email out itineraries to users and people they allow to view the itinerary. 

## Database: MongoDB

NYGHT will utilize a MongoDB as a non-relational database to store user data, event/location data as well as itineraries. 

## Frontend: React / Node.js

Frontend components will be written in React.

## Backend: Express / Node.js

Express will be used to provide adequate response data to the frontend of NYMPH. Models will be made for the user, events, and itineraries.

## **API:** Google Maps

To render out the locations of events, restaurants, etc. NYGHT uses Google Maps API. After confirming an itinerary of events, NYGHT will provide a Google Maps that shows the locations of each place. 

Technical Challenges:
* Rendering a Google Maps that displays the location of the itinerary generated
* Along the chosen locations, render optional locations dependent on the users choices.
* Fetching location data based on user input.

## **API:** Nodemailer

After confirming an itinerary, users will be able to send out an email to themselves as well as others that they'd like to invite to view the events.

Technical Challenges:
* Fetching email information for both the user and parties invovlved
* Correctly sending emails given data returned.



