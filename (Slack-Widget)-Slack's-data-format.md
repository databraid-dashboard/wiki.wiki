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

### A guess at what a message would look like...
Note that this a a guess at this point.

```javascript
{
        "token": "tokentokentokentokentokentokentoken",
        "team_id": "TIDIDIDIDID",
        "api_app_id": "AIDIDIDID",
        "event": {
          "type": "message",
          "channel": "C2147483705",
          "user": "U2147483697",
          "text": "Hello world",
          "ts": "1355517523.000005"
         }
        },
        "event_ts": "1465244570.336841",
        "type": "event_callback",
        "authed_users": [
                "U061F7AUR"
        ]
}
```