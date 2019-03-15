# Welcome to the SJParks wiki!

**San Jose Parks Department Staff and residents** need a notification platform to improve communication with the regular visitors of these parks.

They need **as soon as possible** an App that will be on an online web platform for San Jose use only.

The provided problem is greater than the current deliverable. San Jose has been looking for a fully functional web app that deals with a wider range of services. We are starting with a solution of custom notifications through text directed towards informing regular visitors. 

We started out with this end because introduction of the informative application will spark the interest from regular visitors, and provide the basis of expansion into visitor issue filing widgets and gain immediate feedback.


## Subscriber User Flow

### Subscription through Text

User texts the parkID to our Twilio number, and we check if he's the new member for that park.

- Ex: Texting "ROSE" subscribes the user to Municipal Rose Garden notification list.

### Subscription through the Website

User selects the parks from the Public page and inputs the phone number to subscribe to Text Notifications.

#### Keywords

userResident gets an automatic response for any text they send to our Twilio number. Special keys are "STOP", "unsubscribe", "HELP", "START", and subscription keys created by the Admin.

userResident gets an automatic response for any text they send to our Twilio number.
Special keys are:

- "STOP"
- "unsubscribe"
- "HELP"
- "START"
- And subscription keys created by the Admin.

## Admin User Flow

### Basics Access

* Is able to selects the list of Subscribers and sends messages.

### Premium Access

* All Basics Access
* Is able to view add and delete all list in the system.
* Is able to view add and delete all users in the system.
