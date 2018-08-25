CRG exposes a WebSocket endpoint at ws://localhost:8000/WS/, which is used by screens such as penalty tracking and the overlays to gain access to and change CRG state. This page documents it.

# Actions

Actions are send by the browser, and look like `{"action": "Action Name", ...}`.

## Register

The register action specifies state that the client is interested in knowing and getting updates on. These are provided as paths, which represent subtrees of events. For example:

```
{
  "action":"Register",
  "paths":["ScoreBoard.Team(1).Skater","ScoreBoard.Team(2).Skater",""ScoreBoard.Clock(Jam).Number"]
}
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

State entries are all dotted strings, sometimes with parameters. `Scoreboard.Clock(Jam)` would cover just the jam clock, whereas `Scoreboard.Clock` covers all clocks.

## ScoreBoard

Almost everything of interest is under `ScoreBoard`. There a few top level ScoreBoard settings:

```
{"state": 
  {
    "ScoreBoard.InOvertime": false,
    "ScoreBoard.InPeriod": false,
    "ScoreBoard.OfficialReview": false,
    //  Is the score final?
    "ScoreBoard.OfficialScore": false,

    // Empty string, 1, 2 or O (for Official - i.e. official timeout.)
    "ScoreBoard.TimeoutOwner": "",

    // Which ruleset is in use.
    "ScoreBoard.Ruleset": "00000000-0000-0000-0000-000000000000"

  }
}
```

### ScoreBoard.Clock(Name)

The clocks including their number (e.g. it is jam 5) and time.

```
{"state": 
  {
    "ScoreBoard.Clock(Jam).Time":120000,
    "ScoreBoard.Clock(Jam).MaximumNumber":999,
    "ScoreBoard.Clock(Jam).Name":"Jam",
    "ScoreBoard.Clock(Jam).Direction":true,
    "ScoreBoard.Clock(Jam).InvertedTime":0,
    "ScoreBoard.Clock(Jam).Number":1,
    "ScoreBoard.Clock(Jam).MaximumTime":120000,
    "ScoreBoard.Clock(Jam).MinimumTime":0,
    "ScoreBoard.Clock(Jam).MinimumNumber":1,
    "ScoreBoard.Clock(Jam).Running":false
  }
}
```
## ScoreBoard.Team

Team includes both the team itself, and also the skaters and other related information.

```
{
  "state": {
    # Team name and details.
    "ScoreBoard.Team(2).Name": "White",
    "ScoreBoard.Team(2).Logo": "",

    # Are the various positions in the box?
    # Jammer is the jammer at the start of the jam.
    "ScoreBoard.Team(2).Position(Jammer).PenaltyBox": false,
    "ScoreBoard.Team(2).Position(Pivot).PenaltyBox": false
    "ScoreBoard.Team(2).Position(Blocker1).PenaltyBox": false,
    "ScoreBoard.Team(2).Position(Blocker2).PenaltyBox": false,
    "ScoreBoard.Team(2).Position(Blocker3).PenaltyBox": false,

    # How many TO/ORs the team has remaining.
    "ScoreBoard.Team(2).Timeouts": 3,
    "ScoreBoard.Team(2).OfficialReviews": 1,
    "ScoreBoard.Team(2).RetainedOfficialReview": false,
    # Are we currently in a timeout for this team?
    "ScoreBoard.Team(2).InTimeout": false,
    "ScoreBoard.Team(2).InOfficialReview": false,


    "ScoreBoard.Team(2).Score": 0,        # Total score
    "ScoreBoard.Team(2).LastScore": 0,    # Score at the end of the last jam
    "ScoreBoard.Team(2).LeadJammer": "NoLead",   # NoLead/Lead/LostLead
    "ScoreBoard.Team(2).JamScore": 0,      # Score for this jam
    "ScoreBoard.Team(2).StarPass": false,  # Has there been a star pass?

    # A skater who is currently not skating.
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Name": "",
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Number": "45",
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Flags": "",
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Position": "Bench",
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).PenaltyBox": false,
    # Penalty for this skater.
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Penalty(1).Id": "0f8317f2-108d-445b-8d85-f4243ae7c437",
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Penalty(1).Period": 1,
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Penalty(1).Jam": 1,
    "ScoreBoard.Team(2).Skater(8c975447-d95a-4c2b-8fe8-3073981f8b6e).Penalty(1).Code": "F",
  }
}
```

## ScoreBoard.Settings

Various settings of the scoreboard, largely from the View tab of the Operator controls. These will vary over time as internals change.

```
{
  "state": {
    "ScoreBoard.Setting(ScoreBoard.Preview_BackgroundStyle)": "",
    "ScoreBoard.Setting(ScoreBoard.View_BoxStyle)": "box_flat",
    "ScoreBoard.Setting(ScoreBoard.View_HideJamTotals)": "false",
    "ScoreBoard.Setting(ScoreBoard.View_Video)": "/videos/fullscreen/American Flag.webm",
    "ScoreBoard.Setting(ScoreBoard.Preview_SidePadding)": "0",
    "ScoreBoard.Setting(ScoreBoard.Preview_HideJamTotals)": "false",
    "ScoreBoard.Setting(ScoreBoard.Preview_BoxStyle)": "box_flat",
    "ScoreBoard.Setting(ScoreBoard.View_CurrentView)": "scoreboard",
    "ScoreBoard.Setting(ScoreBoard.View_BackgroundStyle)": "",
    "ScoreBoard.Setting(ScoreBoard.View_Image)": "/images/fullscreen/American Flag.jpg",
    "ScoreBoard.Setting(ScoreBoard.View_SidePadding)": "0",
    "ScoreBoard.Setting(ScoreBoard.Preview_Image)": "/images/fullscreen/American Flag.jpg",
    "ScoreBoard.Setting(ScoreBoard.View_SwapTeams)": "false",
    "ScoreBoard.Setting(ScoreBoard.Preview_SwapTeams)": "false",
    "ScoreBoard.Setting(ScoreBoard.View_CustomHtml)": "/customhtml/fullscreen/example.html",
    "ScoreBoard.Setting(ScoreBoard.Intermission.Intermission)": "Intermission",
    "ScoreBoard.Setting(ScoreBoard.Preview_Video)": "/videos/fullscreen/American Flag.webm",
    "ScoreBoard.Setting(ScoreBoard.Preview_CustomHtml)": "/customhtml/fullscreen/example.html"

  }
}
```

## Custom

See https://github.com/rollerderby/scoreboard/wiki/WebSocket-and-State#set

