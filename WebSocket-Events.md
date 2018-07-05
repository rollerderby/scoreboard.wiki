CRG exposes WebSocket endpoint at ws://localhost:8000/WS/, which is used by screens such as penalty tracking and the overlays. This page documents it.

# Actions

Actions are send by the browser, and look like `{"action": "Action Name", ...}`.

## register

The register action specifies state that the client is interested in knowing and getting updates on. These are provided as paths, which represent subtrees of events. For example:

```
{"action":"Register","paths":["ScoreBoard.Team(1).Skater","ScoreBoard.Team(2).Skater",""ScoreBoard.Clock(Jam).Number"]}
```

would register the skaters on both teams and the jam number.

All existing state will be dumped, and updates will be provided as the state changes.

## ping

The ping action returns a pong response. This is intended as a heartbeat/keepalive to prevent quiet connections getting closed. Clients are recommended to use this every 30s.

# Events

