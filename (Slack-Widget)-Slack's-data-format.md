## Actual Data
### Message posted to channel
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
### Same message as above edited 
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

