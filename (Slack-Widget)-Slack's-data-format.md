## Actual Data
Note that if you are using these as the request body in, say, a Postman mock-up, be sure to only use double quotes.

### Data received from Event API push from the Slack App

#### Message posted to channel
(Note no message ID)
```javascript
{ token: 'EePz7yauzl1u7csGwe3TgZAl',
  team_id: 'T6EJM120J',
  api_app_id: 'A6H3XCD9U',
  event: 
   { type: 'message',
     user: 'U6FMJ3J3Z',
     text: 'Test again',
     ts: '1501627071.787488',
     channel: 'C6DUVSW3A',
     event_ts: '1501627071.787488' },
  type: 'event_callback',
  authed_users: [ 'U6FMJ3J3Z' ],
  event_id: 'Ev6GN0GEHZ',
  event_time: 1501627071 }
```
#### Same message as above edited 
(Since no message ID, might need to utilize timestamp?)
```javascript
{ token: 'EePz7yauzl1u7csGwe3TgZAl',
  team_id: 'T6EJM120J',
  api_app_id: 'A6H3XCD9U',
  event: 
   { type: 'message',
     message: 
      { type: 'message',
        user: 'U6FMJ3J3Z',
        text: 'Test again again',
        edited: [Object],
        ts: '1501627071.787488' },
     subtype: 'message_changed',
     hidden: true,
     channel: 'C6DUVSW3A',
     previous_message: 
      { type: 'message',
        user: 'U6FMJ3J3Z',
        text: 'Test again',
        ts: '1501627071.787488' },
     event_ts: '1501627115.801046',
     ts: '1501627115.801046' },
  type: 'event_callback',
  authed_users: [ 'U6FMJ3J3Z' ],
  event_id: 'Ev6HLYA4EA',
  event_time: 1501627115 }
```

#### Reaction Added
This requires the _reaction_added_ Team Event to be subscribed to in the Slack App.  In the below sample, the `reaction` key within the `event` object describes which reaction was applied.

```javascript
{ token: 'gLifsV1xdQf3wyihcSTTG3kE',
   team_id: 'T6EJM120J',
   api_app_id: 'A6HU27SB1',
   event: 
    { type: 'reaction_added',
      user: 'U6FMJ3J3Z',
      item: 
       { type: 'message',
         channel: 'C6DUVSW3A',
         ts: '1502369796.649453' },
      reaction: 'motor_boat',
      item_user: 'U6FMJ3J3Z',
      event_ts: '1502370238.860773' },
   type: 'event_callback',
   authed_users: [ 'U6FMJ3J3Z' ],
   event_id: 'Ev6LNSMLTD',
   event_time: 1502370238
}
```
### Data received in body of Web API call from server

#### User list response from web API call of `users.list`

Returned data from hitting `https://slack.com/api/users.list?token=xoxp-**********************************`

_All but 1 user removed from data below in the interest of space._

```javascript
{
  "ok": true,
  "members": [
    {
      "id": "U6FMJ3J3Z",
      "team_id": "T6EJM120J",
      "name": "dave.gallup",
      "deleted": false,
      "color": "9f69e7",
      "real_name": "Dave Gallup",
      "tz": "America/Los_Angeles",
      "tz_label": "Pacific Daylight Time",
      "tz_offset": -25200,
      "profile": {
        "first_name": "Dave",
        "last_name": "Gallup",
        "avatar_hash": "52135548cb19",
        "image_24": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_24.jpg",
        "image_32": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_32.jpg",
        "image_48": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_48.jpg",
        "image_72": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_72.jpg",
        "image_192": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_192.jpg",
        "image_512": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_512.jpg",
        "image_1024": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_1024.jpg",
        "image_original": "https://avatars.slack-edge.com/2017-08-09/225695863111_52135548cb19731a5ea3_original.jpg",
        "real_name": "Dave Gallup",
        "real_name_normalized": "Dave Gallup",
        "email": "wm.david.gallup@gmail.com",
        "team": "T6EJM120J"
      },
      "is_admin": true,
      "is_owner": true,
      "is_primary_owner": true,
      "is_restricted": false,
      "is_ultra_restricted": false,
      "is_bot": false,
      "updated": 1502321985,
      "is_app_user": false,
      "has_2fa": false
    },
    
  ],
  "cache_ts": 1502322001
}

```
#### Channel list response from web API call of `channels.list`

Returned data from hitting `https://slack.com/api/channels.list?token=xoxp-**********************************`

_All but 2 channels removed from data below in the interest of space._

```javascript
{
  "ok": true,
  "channels": [
    {
      "id": "C6DUVSW3A",
      "name": "dev",
      "is_channel": true,
      "created": 1501174942,
      "creator": "U6FMJ3J3Z",
      "is_archived": false,
      "is_general": false,
      "name_normalized": "dev",
      "is_shared": false,
      "is_org_shared": false,
      "is_member": true,
      "is_private": false,
      "is_mpim": false,
      "members": [
        "U6FMJ3J3Z"
      ],
      "topic": {
        "value": "",
        "creator": "",
        "last_set": 0
      },
      "purpose": {
        "value": "",
        "creator": "",
        "last_set": 0
      },
      "previous_names": [
        
      ],
      "num_members": 1
    },
    {
      "id": "C6E2XMK4H",
      "name": "general",
      "is_channel": true,
      "created": 1501174784,
      "creator": "U6FMJ3J3Z",
      "is_archived": false,
      "is_general": true,
      "name_normalized": "general",
      "is_shared": false,
      "is_org_shared": false,
      "is_member": true,
      "is_private": false,
      "is_mpim": false,
      "members": [
        "U6FMJ3J3Z",
        "U6KESJ1BN"
      ],
      "topic": {
        "value": "Company-wide announcements and work-based matters",
        "creator": "U6FMJ3J3Z",
        "last_set": 1501174784
      },
      "purpose": {
        "value": "This channel is for team-wide communication and announcements. All team members are in this channel.",
        "creator": "U6FMJ3J3Z",
        "last_set": 1501174784
      },
      "previous_names": [
        
      ],
      "num_members": 2
    },

  ]
}
```

## Dispatched Event Sample Data

Slack calls the data pushed to our endpoint via its Event API a "dispatched event".  Here is an example they give for an event type of `reaction_added`.

Note that they say the data will be in `Content-Type: application/json`.  However, the example object below is not wrapped in an top-level array.

```javascript
{
        "token": "z26uFbvR1xHJEdHE1OQiO6t8",
        "team_id": "T061EG9RZ",
        "api_app_id": "A0FFV41KK",
        "event": {
                "type": "reaction_added",
                "user": "U061F1EUR",
                "item": {
                        "type": "message",
                        "channel": "C061EG9SL",
                        "ts": "1464196127.000002"
                },
                "reaction": "slightly_smiling_face"
        },
        "event_ts": "1465244570.336841",
        "type": "event_callback",
        "authed_users": [
                "U061F7AUR"
        ]
}
```

