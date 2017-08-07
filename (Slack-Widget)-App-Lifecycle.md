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

<img width="833" alt="screen shot 2017-07-28 at 2 51 21 pm" src="https://user-images.githubusercontent.com/22224664/28737652-5f22e038-73a4-11e7-8abb-f2d7a6756d76.png">

* In the regular Slack application, a user posts a new message to the channel.
* The Internal Slack App sees that a new message has been posted and fires off the event to the specified webhook on the Databraid-Slack-api.  
* The server receives the new event and records it in the database.
* The server then sends that message (or a bundle of them) to the Google API for Sentiment Analysis.  
* The server receives the response from the Sentiment Analysis.
* The server saves the sentiment value in the database.
* Redis is somehow triggered to push the new data to the client (???)
* The client displays the new message on the widget.

#### Backend Flowchart

![image](https://user-images.githubusercontent.com/22224664/29038035-ef5b69f0-7b5a-11e7-8f26-392f48e2363e.png)
