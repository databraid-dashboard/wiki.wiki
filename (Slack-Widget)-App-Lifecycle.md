Intended to keep track of both the things that will need to be done to set the app up for the dashboard as well as the event flow when a new message is posted to the channel.

## Initial Setup

Before the Databraid Slack Widget can be used on the dashboard, a few things need to happen.

* A google account will need to be set up for the Sentiment Analysis component to function.  _Note that this includes providing a credit card number._
  * An authorization token will be provided which is needed in the configuration.
* A Slack App will need to be installed for the team owning the channel(s) which will be monitored on the dashboard.  Admin access is required for this.
  * The Slack App will need to be provided the Databraid-Slack-api's endpoint route. (e.g. - yourdomain.com/webhook)

## Configuration of the Widget

(TBD)
* assign the channel

## New Message Process
This describes what happens when a new message is posted to the channel.

![image](https://user-images.githubusercontent.com/22224664/29038197-adace26c-7b5b-11e7-98c3-0b240be40560.png)

_Prior a message being posted, a Slack App must be built in Slack and installed in the Slack Team. Additionally, a web socket has been established between the server and the client to watch for incoming data to the client._

* In the regular Slack application, a user posts a new message to the channel.
* The Internal Slack App sees that a new message has been posted and fires off the event to the specified webhook on the Databraid-Slack-api.  
* The server receives the new event and records it in the database.
* The server sends that message to the Slack Widget through a web socket so it can be immediately displayed.
* The client displays the new message on the widget.
* The server then sends that message (or a bundle of them) to the Google API for Sentiment Analysis.  
* The server receives the response from the Sentiment Analysis.
* The server saves the sentiment value in the database.
* The server sends the score data to the client (again, via a web socket) to update the sentiment score.
* The client displays results of the new sentiment score.

#### Backend Flowchart

This is a more step-by-step representation of what the express server is doing when a new message is added to the Team's Slack Channel.

![image](https://user-images.githubusercontent.com/22224664/29038035-ef5b69f0-7b5a-11e7-8f26-392f48e2363e.png)
