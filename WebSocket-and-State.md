CRG exposes WebSocket endpoint at ws://localhost:8000/WS/, which is used by screens such as penalty tracking and the overlays. This page documents it.

# Actions

Actions are send by the browser, and look like `{"action": "Action Name", ...}`.

## Register

The register action specifies state that the client is interested in knowing and getting updates on. These are provided as paths, which represent subtrees of events. For example:

```
{"action":"Register","paths":["ScoreBoard.Team(1).Skater","ScoreBoard.Team(2).Skater",""ScoreBoard.Clock(Jam).Number"]}
```

would register the skaters on both teams and the jam number.

All existing state will be dumped, and updates will be provided as the state changes.

## Ping

The ping action returns a pong response. This is intended as a heartbeat/keepalive to prevent quiet connections getting closed. Clients are recommended to use this every 30s.

## Penalty

Penalty creates, updates, or edits a penalty. For example:

```
{"action":"Penalty",
  "data":{
    "teamId":1,
    "skaterId":"16d1ac9b-2f8a-4f11-984f-2472f4864c9d",
    "penaltyId":null,
    "period":"1",
    "jam":"1",
    "code":"A",
    "fo_exp":false
  }
}
```
Creates a penalty with code `A` on the 1st team in the first jam and period. This penalty is not for the foul out expulsion field.

If the code is null then the given penalty is deleted. This requires either that a `penaltyId` is provided or `fo_exp` is true.

## Set

Set allows the browser to store state. This is used in the overlays to remember which client-side options were set. For example:

```
{"action":"Set","key":"Custom.Overlay.Mode","value":"green"}
```

The `key` must start with `Custom.`, and values can be any string. `null` is also valid, which will delete the given key. If a WS client was registered for `Custom.Overlay.Mode`, it would be informed about the above value.

# State

State entries are all dotted strings, sometimes with parameters 

## Scoreboard

Almost everything of interest is 


## Custom

See https://github.com/rollerderby/scoreboard/wiki/WebSocket-Events#set

