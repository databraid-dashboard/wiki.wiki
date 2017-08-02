This instruction set relies heavily on Slack's demo [here](https://medium.com/slack-developer-blog/enhancing-slacks-events-api-7535827829ab).

## Local Setup
This is the process we successfully used to build out an initial, functional app which can be authorized by a Slack user and which will then push events to our server's webhook when a message is posted or edited on any of a team's channels.

__What you will need:__
- A built express server
- [ngrok](https://ngrok.com/)
- Slack's [slack-verify](https://www.npmjs.com/package/@slack/events-api) utility. _(This will be installed via `npm`.  No need to download this from the link.)_
- [Postman](https://www.getpostman.com/)
- [dotenv](https://www.npmjs.com/package/dotenv) _(This will be installed via `npm`.  No need to download this from the link.)_

### Create Slack App
Begin by creating a new Slack App within Slack's ecosystem 

1. Navigate to [slack.com/apps](https://api.slack.com/apps?new_app=1) to create a new App.  (Be sure you are signed into the correct team.)

2. Give the App a new name (We used "Databraid_Slack_Widget".) Select the correct development team and click on the green button to create the new App.

3. You will be sent to the "Basic Information" section of the new App's configuration page.  Scroll down to the "App Credentials" portion of the "Basic Information" section and note the values shown there.  There are three important values which should all be populated, already.  They are:
    - _Client ID_
    - _Client Secret_
    - _Verification Token_

_(Note: If these values are not yet populated, you can force them by going to the "Event Subscriptions" portion and entering a bogus URL into the "RequestURL" field such as `https://aintgonnawork.com`.  This will fail to verify, of course, but will create the above values.)_

### Link Slack App to local server
At this point, you'll move to your local server.  It is assumed you have at least a basic express server constructed with routing functionality.  

1. In the express server, set up a `POST` route to handle the Event API's pushed events.  For our server, the route will be `/slack/events`.  Have it console log the body, for now.
```javascript
    //in the 'slack' route file
    router.post('/events', function(req, res, next) {
      console.log(req.body);
      res.send('SLACK');
    });
```

2. Next, you'll set up the localhost route to be accessible from an outside URL using https.  For this, we will use the [ngrok](https://ngrok.com/) utility.  This is free.  Download the utility and unzip it somewhere nice.  Then run it using the route and `localhost` port you will need.  We will be using port 3000.  (`ngrok http 3000`).  This will launch a forwarding service and a monitoring screen with some relevant info displayed.  The only one we care about is the mapping from the `https` URL to the localhost port.  __Note: If you close `ngrok`, you'll have to redo some of these steps when you restart it since it will issue you a new subdomain.  Better not to do it if you don't have to.__

3. Now the route above using port 3000 is accessible to the outside world and appears to be an https site.  You can test this by starting the express server and pointing Postman to the `https` site listed in the `ngrok` monitoring screen appended with the RequestURL path (`/slack/events`) Send a `POST` request with something in the body.  If everything is connected right, you should see that body logged in the server's console.

4. With the URL established, we now need to verify it with the Slack App.  To do this, we will need a slack utility called `slack-verify`.  Add it to your server as a dev-dependency like so `npm i -D @slack/events-api`.  Once installed, you should be able to see the `slack-verify` utility in your express server at `node_modules/.bin/slack-verify`.
    - Go to the Slack App configuration and fetch the _Verification Token_ value.  
    - Shut down the express server on 3000 if it is running and use the `slack-verify`utility as described below to start a server on port 3000. 
        - `./node_modules/.bin/slack-verify --token <token> --path=/slack/events --port=3000` 
        - Use your token after the `--token` flag.  
        - Omitting the path and/or the port flags will default to those values so - y'know - whatever.
The server should now be running.

5. On the Slack App configuration page under the "Event Subscriptions" section, put the ngrok'd URL with the full path into the field for "RequestURL".  It should automatically attempt to verify the site and - assuming you did everything right - will.

6. Shut down the verification server on 3000.  It has served its purpose and may now be cast aside with disdain like a greasy hamburger container.

### Set up OAuth connection
To set up OAuth 2.0 with Slack, we'll need to add Slack's pre-built button to our page and configure some things so that a user will be able to see the button on our widget, click it, sign in with slack and be redirected to our widget which passes us a verification token.

1. Build new html for the button and add to route.
- set redirect URL
- set scopes?  Or was this done automatically?

### Setup push connection
- set RequestURL (outgoing webhook)
- update authorization on slack.com
- test posting a message to a channel and seeing in console

## Walkthrough of finished product
