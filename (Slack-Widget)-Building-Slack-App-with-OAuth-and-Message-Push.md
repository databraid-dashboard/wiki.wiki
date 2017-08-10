This instruction set relies heavily on Slack's demos [here](https://medium.com/slack-developer-blog/enhancing-slacks-events-api-7535827829ab) and [here](https://api.slack.com/tutorials/app-creation-and-oauth).

__Note: These instructions were originally written using ngrok. We then changed to localtunnel.  As a consequence, the instructions describe the correct localtunnel setup but the screenshots show ngrok URLs.  Just pretend they are the correct localtunnel URLs.__

## Local Setup
This is the process we successfully used to build out an initial, functional app which can be authorized by a Slack user and which will then push events to our server's webhook when a message is posted or edited on any of a team's channels.

__What you will need:__
- A built express server
- [localtunnel](https://localtunnel.github.io/www/) _(This will be installed via `npm`.  No need to download this from the link.)_ or [ngrok](https://ngrok.com/)
- Slack's [slack-verify](https://www.npmjs.com/package/@slack/events-api) utility. _(This will be installed via `npm`.  No need to download this from the link.)_
- [Postman](https://www.getpostman.com/)
- [dotenv](https://www.npmjs.com/package/dotenv) _(This will be installed via `npm`.  No need to download this from the link.)_

### Create Slack App
Begin by creating a new Slack App within Slack's ecosystem 

1. Navigate to [slack.com/apps](https://api.slack.com/apps?new_app=1) to create a new App.  (Be sure you are signed into the correct team.)

2. Give the App a new name (We used "Databraid_Slack_Widget".) Select the correct development team and click on the green button to create the new App.

    ![image](https://user-images.githubusercontent.com/22224664/28879240-8255f9cc-7756-11e7-928c-cb03a38453ef.png)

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

2. Next, you'll set up the localhost route to be accessible from an outside URL using https.  For this, we will use [localtunnel](https://localtunnel.github.io/www/). (See [this note on ngrok vs localtunnel]((Slack-Widget)-ngrok-vs-localtunnel).) Install the application as a dev dependency using npm (`npm install -D localtunnel`).  Then, open a new terminal window and run it using the `localhost` port and subdomain you will need.  We will be using port 8000 and a subdomain of __databraid__.  (`lt --port=8000 --subdomain=databraid`).  This will launch a forwarding service which needs to stay up and running.  Now, you may access your localhost at that port using an external URL from anywhere at `databraid.localtunnel.me`.

3. Now the route above using port 8000 is accessible to the outside world and appears to be an https site.  You can test this by starting the express server and pointing Postman to the `https` site listed above appended with the RequestURL path (`https://databraid.localtunnel.me/slack/events`) Send a `POST` request with something in the body.  If everything is connected right, you should see that body logged in the server's console.

    ![image](https://user-images.githubusercontent.com/22224664/28880795-ef4055b0-775a-11e7-86fc-c62e867bdee1.png)

    _In the terminal, you will see something like..._

    ![image](https://user-images.githubusercontent.com/22224664/28880883-3899fda6-775b-11e7-9374-a22b132e3563.png)

4. With the URL established, we now need to verify it with the Slack App.  To do this, we will need a slack utility called `slack-verify`.  Add it to your server as a dev-dependency like so `npm i -D @slack/events-api`.  Once installed, you should be able to see the `slack-verify` utility in your express server at `node_modules/.bin/slack-verify`.
    - Go to the Slack App configuration and fetch the _Verification Token_ value.  
    - Shut down the express server on 8000 if it is running and use the `slack-verify`utility as described below to start a server on port 8000. 
        - `./node_modules/.bin/slack-verify --token <token> --path=/slack/events --port=8000` 
        - Use your token after the `--token` flag.  
        - Omitting the path and/or the port flags will default `/slack/events` and port `3000` ...so - y'know - whatever.

    The server should now be running. It should state something like...

    _The verification server is now listening at the URL: http://:::8000/slack/events_

5. On the Slack App configuration page under the "Event Subscriptions" section, toggle the slider to turn on the subscriptions and put the ngrok'd URL with the full path into the field for "RequestURL".  It should automatically attempt to verify the site and - assuming you did everything right - will.  

    ![image](https://user-images.githubusercontent.com/22224664/28881960-a556d0a6-775e-11e7-94c7-e969ac91078b.png)

6. Now (still on the Slack App "Event Subscriptions" section), add an subscription to the Team events portion.  We'll have it listen for __message.channels__.  Be sure to click on the "Save changes" button when done.

    ![image](https://user-images.githubusercontent.com/22224664/28897241-b046de6c-7794-11e7-84cd-94ac10dcfa88.png)

7. Once the subscriptions changes are saved, you should see a yellow warning at the top of the slack page stating that it needs further authorization to make it all work.  

    ![image](https://user-images.githubusercontent.com/22224664/29176174-f3d16cae-7d9f-11e7-95fe-6a21739b9611.png)

    Click on that link and authorize the new permission scopes.

    ![image](https://user-images.githubusercontent.com/22224664/29176303-4bcca9aa-7da0-11e7-8dca-c3407f5d88ad.png)

    What I _think_ is happening here is that the Slack App build site is trying to be very helpful.  Because you added some events to your subscription list for which you do not have permission scopes explicitly listed, it prompts you to add them so everything can work smoothly.

8. Shut down the verification server on 8000.  It has served its purpose and may now be cast aside with disdain like a greasy hamburger wrapper.

### Set up OAuth connection
To set up OAuth 2.0 with Slack, we'll need to add Slack's pre-built button to our page and configure some things so that a user will be able to see the button on our widget, click it, sign in with slack and be redirected to our widget which passes us a verification token.

1. Go [here](https://api.slack.com/docs/slack-button#add_the_slack_button) and use the tool to get html to build a new file for the button and add to route.  Select the correct App name and use 'bot' as the scope. Copy the resulting html into the new file. We'll rip off the slack demo and call it _add_to_slack.html_.

    ![image](https://user-images.githubusercontent.com/22224664/28884671-adc5fc68-7767-11e7-9570-236a71741cfb.png)

2. Supply the newly-created html file to the base route you will use.  We will set ours at `/slack/auth`.

    ```javascript
    // in the slack route
    router.get('/auth', (req, res) =>{
        res.sendFile(__dirname + '../assets/html/add_to_slack.html');
    });
    ```

3. In the Slack App page, go to the _OAuth & Permissions_ section and enter a new URL into the _Redirect URLs_ area by clicking on the "Add a new Redirect URL" button, then entering a new URL to handle the redirect (we will use `/slack/auth/redirect`), then click on the "Add" button and finally the "Save URLs" button.

    ![image](https://user-images.githubusercontent.com/22224664/28885065-3fd7d71a-7769-11e7-9fe9-f9d678646785.png)

## Walkthrough of finished product

To see the working product in action, you should be able to do the following:

1. Start the express server listening on port 8000 (if not already running).
2. Start the localtunnel service to map `https://databraid.localtunnel.me` to `localhost:8000` (if not already running).
3. Point a browser window to `https://databraid.localtunnel.me/slack/auth` to see the Slack login button.
4. Click it and sign in with slack.
5. Get redirected back to `https://databraid.localtunnel.me/slack/auth/redirect`. 
6. Go the the slack channel and enter a new message.
7. View the contents of the event object in your console window.

Of course, this is just a proof-of-concept.  The URLs/endpoints and other things may need to change to accommodate the finished product. 