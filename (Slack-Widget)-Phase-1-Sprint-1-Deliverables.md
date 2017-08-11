# Databraid Slack widget Phase 1, Sprint 1 Deliverables

## Wireframe
#### Login View
![login view minimal](https://user-images.githubusercontent.com/22224664/28696247-4557e40c-72e9-11e7-920b-31f5300d9b81.png)

#### Message Display View
![messages view minimal](https://user-images.githubusercontent.com/22224664/28696268-64291626-72e9-11e7-8ae2-c88e1d0f57dc.png)

#### Sentiment Analysis View
![sentiment analysis view](https://user-images.githubusercontent.com/22224664/28696286-80440348-72e9-11e7-885c-d7cb98960cf1.png)

## User Stories

### General User
- As a user, I want to be able to sign into slack when the widget first loads.
- As a user, I want to be able to see the current messages for a given slack channel.
- As a user, I want to be able to scroll through the previous n messages.
- As a user, I want to be able to see the channel's name.
- As a user, I want to see what the general sentiment of the channel is at a glance.
- As a user, I should be able to see the username of the message's poster as well as the timestamp.


### Stretch (beyond MVP)
- As a user, I should be able to see the widget cycle through multiple channels when multiple are set.
- As a user, I should be able to select which channel to view at a given moment when multiple are set.
- As a user, I should be able to see the user's avatar beside any message they posted.
- As a user, I should be able to click on the emoji to reveal more info about the sentiment.
- As a user, I should be able to see the channel's sentiment history represented visually (line graph).
- As a user, I should be able to set filters on what portion of the channel's messages and responses are used in the sentiment analysis either by date or by last n messages or by user(s).

## ERD
![screen shot 2017-07-27 at 3 43 31 pm](https://user-images.githubusercontent.com/22224664/28695317-43bc267c-72e3-11e7-96d4-7c1adf18272d.png)

## API Documentation
### Endpoints

Method | Path | body | success | error | response | Notes
--- | --- | --- | --- | --- | --- | ---
GET | `/messages` | _empty_ OR {lastId: n} | 200 | 404 | array of messages | If the body is empty, this will return all messages within window (e.g. - last 1000), otherwise it will return all messages with an ID greated than that provided.
GET | `/channels` | _empty_ | 200 | 404 | array of channels | 
GET | `/users` | _empty_ | 200 | 404 | array of objects containing users and avatar urls | 
GET | `/scores` | filter params | 200 | 404 | {scorefilter params} | This is related to the stretch goal, only. Will return an array of objects containing score-related info by timestamps to be graphed.
POST | `/slack/events` | event data from Slack (see [example](https://github.com/databraid-dashboard/wiki/wiki/(Slack-Widget)-Slack's-data-format)) | 200 | 500 | _none_ | This is where the Slack App will push events to.
POST | `/slack/auth` | User authentication | 200 | 404 | _none_ | This is where users will go to begin OAuth process.
POST | `/slack/auth/redirect` | Slack data supplied as query params: ?code=xxx | 200 | 404 | response values as query params: ?code=xxx&client_id=xxx&client_secret=xxx&redirect_uri=xxx | On successful grant of Access key, this is where Slack's OAuth process will redirect browser.


### 3rd-Party API used
Our widget will utilize two 3rd-Party APIs.  They are:
* __Google Cloud Natural Language API__ - Used to generate Sentiment Analysis scoring on the channel's message history.
* __Slack Event API__ - Interfaces with the Slack channel.