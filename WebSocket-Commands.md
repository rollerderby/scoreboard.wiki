CRG uses the WebSocket protocol to allow frontend screens to set or retrieve information in the backend state. This page will document the basic syntax of the commands used for this purpose.

In order to use these commands, the following scripts must be loaded.  This will usually be via a "script" command in the HTML file.

```
/external/jquery/jquery.js
/json/core.js
```
Note that as JavaScript commands, all of the WS.* commands are case sensitive.  WS.Register() will work, ws.register() will not.

## Initialization

To initialize a connection with the server, the script must contain the following two lines.  No parameters are required.  If these two commands are NOT called, any attempt to query the state will return "undefined".

```javascript
WS.Connect();
WS.AutoRegister();
```

## Registering Channels

The WS.Register() command is used to establish a listener for a given channel or set of channels. In order to access a value within the backend state, a corresponding "Register" command must be executed first.

### WS.Register( "_channel_" );

Simply registers the channel for listening.  

```javascript
WS.Register( "ScoreBoard.Clock(Period).Time");
```

### WS.Register( [ "_channel1_", "_channel2_", "_channel3_" ]);

Registers a group of channels.

```javascript
WS.Register( ["ScoreBoard.Clock(Period).Time", 
              "ScoreBoard.Clock(Jam).Time"
            ]);
```
### WS.Register( "_channel_", function( _key_ , _value_ ) { _callback function_ });

Registers a channel for listening and sets a callback function which is executed every time the value of the channel changes.  For example, this could be used to update a scoreboard display every time a score value changes:

```javascript
WS.Register( "ScoreBoard.Team(1).Score", function(k, v) {
    updateScore(k,v);
})
```

This example would call the "update score" function each time team 1's score changed. The first variable, usually called "k" or "key", passes the name of the channel that was updated.  The second variable, usually called "v" or "value", passes the value the channel was changed to. The key and value will be passed into the function using whatever names are declared in the "function" definition.

In this example, if Team 1's score changed to 33, the following command would be executed:

```javascript
updateScore( "ScoreBoard.Team(1).Score", 33);
```

### WS.Register( [ "_channel1_", "_channel2_", "_channel3_" ], function( _key_, _value_) { _callback function_ });

Registers a listener to execute the same callback function if ANY of the channels in the list change.

```javascript
WS.Register([ "ScoreBoard.Clock(Period).Running",
              "ScoreBoard.Clock(Jam).Running",
              "ScoreBoard.Clock(Intermission).Running"
            ], function(k,v) {
                manageClocks(k,v);
            });
```

The "k" or "key" parameter is used here to allow the callback function to determine which channel changed to trigger execution of the function.

### Child Properties

Any properties which are children of a registered channel can also be accessed without a further registration.  For example,

```javascript
WS.Register( "ScoreBoard.Team(1).Skater");
```

will allow the script to access the property "ScoreBoard.Team(1).Skater.Number".

### Wildcards

An asterisk may be used as a wildcard for values in parentheses.

```javascript
WS.Register( "ScoreBoard.Team(*).Name");
```

will allow the script to acces either "ScoreBoard.Team(1).Name" or "ScoreBoard.Team(2).Name".  To get the value of the wildcard, access it via the key variable as shown:

```javascript
WS.Register( "ScoreBoard.Team(*).Score", function(k,v) {
    updateScore(k,v);
});

function updateScore(k,v){
    var team = k.Team;
}
```

The variable "team" now contains the value of the wildcard.  Remember that javascript is case sensitive!  "k.team" would not have worked in this case.

## Get State Values

Once a channel is registered, its value can be retrieved.  This includes from functions that are NOT callback functions for the channel. This is accompished via the WS.state() command.

WS.state[ _channel_ ]

This returns the value of a registered channel. It returns _undefined_ for unregistered channels. It also returns _undefined_ if the WS.Connect() and WS.AutoRegister() commands have not been issued.  Note the capitalization and use of square brackets rather than parentheses.

Example:

```javascript
WS.Register( "ScoreBoard.Team(1).Score");

manageScore(k, v) {
    var score = WS.state["ScoreBoard.Team(1).Score"];
}
```

## Set State Values

Values in the state can be set using the WS.Set() command.

WS.Set( _channel_, _value_ );

Channels do NOT need to be registered in advance to use the WS.Set command.

Example:
```javascript
WS.Set("ScoreBoard.Team(1).Score", 44);
```
This will set the value of team 1's score to 44.

# Legacy Information (The information below applies to CRG 3.9, although some may still be valid)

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
{"action":"Set","key":"ScoreBoard.FrontendSettings.Custom.Overlay.Mode","value":"green"}
```

The `key` must start with `ScoreBoard.FrontendSettings.`, and values can be any string. `null` is also valid, which will delete the given key. If a WS client was registered for `ScoreBoard.FrontendSettings.Custom.Overlay.Mode`, it would be informed about the above value.

The `ScoreBoard.FrontendSettings.Custom` prefix is for 3rd party use, by code that isn't part of the core scoreboard such as custom screens.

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


## ScoreBoard.PenaltyCode

The loaded penalty codes.

```
{
  "state" : {
    "ScoreBoard.PenaltyCode.?" : "Unknown",
    "ScoreBoard.PenaltyCode.A" : "High Block",
    "ScoreBoard.PenaltyCode.B" : "Back Block",
    "ScoreBoard.PenaltyCode.C" : "Illegal Contact,Illegal Assist,OOP Block,Early/Late Hit"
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


## ScoreBoard.Stats

These are per jam stats, which are updated both during and after a jam as appropriate.

```
{
  "state" : {
    // This jam lasted about 39 seconds.
    "ScoreBoard.Stats.Period(1).Jam(1).JamClockElapsedEnd" : 39200,
    "ScoreBoard.Stats.Period(1).Jam(1).PeriodClockElapsedEnd" : 39200,
    "ScoreBoard.Stats.Period(1).Jam(1).PeriodClockElapsedStart" : 0,
    "ScoreBoard.Stats.Period(1).Jam(1).PeriodClockWalltimeEnd" : 1535219111641,
    "ScoreBoard.Stats.Period(1).Jam(1).PeriodClockWalltimeStart" : 1535219072449,

    // Team 1 scored no points, didn't get lead, had a star pass, and the 
    // skater who started as the pivot ended the jam in the box.
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).JamScore" : 0,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).LeadJammer" : "NoLead",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).OfficialReviews" : 1,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(4371296a-9d43-48fe-86a0-9437071ccbcc).Id" : "4371296a-9d43-48fe-86a0-9437071ccbcc",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(4371296a-9d43-48fe-86a0-9437071ccbcc).PenaltyBox" : false,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(4371296a-9d43-48fe-86a0-9437071ccbcc).Position" : "Jammer",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(f9d3bd1a-675f-48f4-bbc8-3884ba276e9f).Id" : "f9d3bd1a-675f-48f4-bbc8-3884ba276e9f",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(f9d3bd1a-675f-48f4-bbc8-3884ba276e9f).PenaltyBox" : true,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Skater(f9d3bd1a-675f-48f4-bbc8-3884ba276e9f).Position" : "Pivot",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).StarPass" : true,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).Timeouts" : 3,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(1).TotalScore" : 0,

    // Team 2 scored 9 points and got lead.
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).JamScore" : 9,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).LeadJammer" : "Lead",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).OfficialReviews" : 1,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(16487d8b-be89-4c07-9645-44aea696b89b).Id" : "16487d8b-be89-4c07-9645-44aea696b89b",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(16487d8b-be89-4c07-9645-44aea696b89b).PenaltyBox" : false,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(16487d8b-be89-4c07-9645-44aea696b89b).Position" : "Jammer",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(5b524621-d04d-4892-9e45-09722125c707).Id" : "5b524621-d04d-4892-9e45-09722125c707",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(5b524621-d04d-4892-9e45-09722125c707).PenaltyBox" : false,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Skater(5b524621-d04d-4892-9e45-09722125c707).Position" : "Pivot",
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).StarPass" : false,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).Timeouts" : 3,
    "ScoreBoard.Stats.Period(1).Jam(1).Team(2).TotalScore" : 9
  }
}
```


## ScoreBoard.FrontendSettings

See https://github.com/rollerderby/scoreboard/wiki/WebSocket-and-State#set

