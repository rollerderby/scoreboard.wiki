**Note:** As of version 3.9.5 Policies have been removed and the respective settings have been moved to the ruleset.

Policies are certain behaviors of the scoreboard which can be customized.  In almost all cases, the default values are to be preferred, but there may be situations where some of these would need to be adjusted.  If you are using other means of accessing the scoreboard information (video overlay, mobile operator controls, etc.) it is recommended to test the effect of altering a policy ahead of time.

**Clock Sync** - (Default - enabled) Forces all clocks to change in synch.  This provides a smoother appearance but possibly less accurate timekeeping.  Since the maximum error is only half a second, forced synchronization is usually to be desired, as it provides a less confusing experience for the audience and participants.

**Intermission Clock Start** - (Default - enabled) Starts the intermission clock automatically at the end of periods and sets the period number to the prior period.  If you don't want the intermission clock to start automatically, disable this policy.

**Intermission Clock Stop** - (Default - enabled) Resets the scoreboard to a "ready to go" state at the end of an intermission, including the pregame intermission.  If this policy is enabled, you can select precisely which steps you wish the scoreboard to take.  Note that this steps will only occur if the intermission clock runs out naturally, and will not trigger if it is manually set to zero, or if a jam is started while the intermission clock is still running.
  * *Jam Reset Time* - Resets the jam clock.
  * *Period Increment Number* - Raises the period by 1.
  * *Jam Reset Number* - Resets the jam number to 1.
  * *Period Reset Time* - Resets the period clock
  * *Period Reset Number* - Resets the period number to 1. (Incompatible with "Period Increment Number")
  * *Jam Increment Number* - Raises the jam number by 1. (Incompatible with "Jam Reset Number")
  * *Reset Official Revews* - Returns official reviews to their default count for each team.

**Jam Clock Ends Overtime** - (Default - enabled) During an overtime jam, this takes the scoreboard out of "Overtime" mode as soon as the jam clock expires.

**Lineup Clock Resets Jam Time** - (Default - disabled) When this option is enabled, the lineup clock will only run to zero (if counting down) or its maximum time (if counting up) and then the lineup clock will stop and the jam clock will be reset.  Not appropriate for games using WFTDA standard procedures.

**Lineup Clock Starts Jam** - (Default - disabled) Allows the jam to start automatically without intervention by the scoreboard operator.  Should not be used in game situations without an *extremely* attentive jam timer. Input boxes allow the jam start times to be set for normal and overtime jams.

**Lineup Clock Starts Timeout** - (Default - disabled) Automatically starts a timeout if the jam is not started on time.  If this policy is enabled, if the "Start Jam" button is not pressed before the lineup clock reaches the "Timeout Trigger Time," then a timeout will automatically start.  The "Period Rollback Time" is used to adjust the scoreboard so that the timeout effectively happened *exactly* at the end of the lineup time.  It should be set to the difference between a normal lineup time and the timeout trigger time.

**Overtime Lineup Time** - (Default - enabled) There's a lot of words here.  Basically, it just means that after you have a 60 second lineup time for an overtime jam, the scoreboard automatically goes back to your default value afterwards.  Double overtime works just fine with this policy enabled, so there's very little reason why you would want to enable it.  The "Overtime Lineup Time" text box sets the default value suggested to the operator when they start an overtime jam.

**Page: overlay.html** - (Default - enabled) Configures the appearance of the video overlay.  Primarily for debugging, test before using.

**Page: scoreboard.html** - (Default - enabled) Another debugging option.  Leave it alone.

**Period Clock Controls Lineup Clock** - (Default - Enabled) Resets the lineup clock at the end of the period.  Very little effect in practice, since the lineup clock isn't visible at the start of the next period.

**Period Clock Resets Official Score** - (Default - Enabled) Changes the score to "unofficial" at the end of the period. Unless you want to go straight to "official score," leave this enabled.