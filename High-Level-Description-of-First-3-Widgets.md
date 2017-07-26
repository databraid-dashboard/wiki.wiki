# Initial Widget Descriptions

Here are the 3 widgets and their high level user stories (to be further fleshed out by y'all)

## Slack

This widget will involve building a "Slack App", as well as using a JS sentiment analysis library

For a given Slack channel, users:

- Should be able to see the most recent N posts
- Should be able to see the overall sentiment of the channel over a given period of time
  - Also for a given user
  - Taking reactions into consideration

## Transit

This widget will involve place specific real time information and potentially many APIs

For a given time, location, and destination, users:

- Should be able to see their options for traveling from the current location to the desired destination(s)
- Should be notified of any noteworthy conditions such as traffic accidents or system delays
- Should be informed of the best option
- Should be given notification when departure is needed to utilize best option

## GitHub

This widget will provide data visualizations accross a wealth of GitHub API data. Depending on the ambition of the team members, it may involve using GraphQL.

For a given repo, user, or team (potentially with authorization credentials) users:

- Should be presented with interactive data visualizations on meaningful information
  - Most recent N commit messages
  - User stats
  - Repo stats
  - Org stats
  - We could really go on