__Note: this is currently a rough draft.__
## Prerequisites

Before the Slack widget can operate, a few things need to be in place...

* A [Slack](slack.com) Team and Channels needs to exist and an admin account is available to use.
* The Databraid-Slack-Widget App needs to be set up and accessible for the Slack team.
* A Google Natural Language Processing (NLP) account must be established.
* Either a secure (https) external URL is available on which to host the widget's backend or the server is running locally with a tunneling service (such as localtunnel or ngrok).

## Setup

1. At the Slack App Management page, install _Databraid-Slack-Widget_ for your team.
    1. Take note of the values in the "Basic Information" section and use them to populate the `.env` file on the API server.
    1. At the Slack App Management page, populate Outgoing Webhook URL.
    1. At the Slack App Management page, populate the OAuth redirect URL.
1. Do google stuff (@meghan - need info from you on this)
1. Launch the widget's API server.
1. Verify the API server using Slack's `slack-verify` utility.
1. If necessary, launch the localhost tunneling service (localtunnel or ngrok).
1. Launch the SPA server
    1. Point the SPA server to the API's URL.
    1. Click on the Slack button and log in, get authorized and get returned to the widget/dashboard.
