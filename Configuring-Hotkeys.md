This page has been updated for Version 4
***

# Configuring Hotkeys

CRG Scoreboard allows to you assign keys to commands in the main operator screen.  For example, you
can assign the "g" key to start the jam, or "f" to add one point to the team on the left.  Any button
visible on the main operator screen can be assigned a hotkey.

Jammer and Pivot selection buttons can also be assigned hotkeys. These will be remembered, if the same stored team is assigned to the same side of the scoreboard later on.

Each operator can set their own hotkeys, which will be retained on the local computer only.  Setting hotkeys
on one server does NOT configure them on another, and a hard reset of the scoreboard will delete saved
configurations.

## Assigning Hotkeys

To begin assigning hotkeys, click the "Edit Key Controls" button near the top of the screen.

**Important:** When you are done assigning hotkeys, *do not forget* to press the "Edit Key Controls"
button again to exit the configuration mode.  You will *not* be able to operate the scoreboard until
you do this.  More than one scoreboard operator has been bitten at the start of a game because they forgot
this step! (Not literally bitten, you understand.  At least, not as far as I know.)

For each key you wish to assign:
* Move the mouse over the action on the operator screen
* Press the key that you wish to assign to that action
* Confirm that the key you just pressed now appears on the screen next to the action

To assign a different key to an action:
* Move the mouse over the action and press the new key

To change what action is assigned to a key:
* Move the mouse over the new action you wish to assign to the key
* Press the key *three* times
* Select "Assign <key> to only this control, remove from the other 1 control."

It is possible to assign multiple actions to a single key.  As this can have unitended consequences,
take care that you are careful how you use this feature.

To assign multiple actions to a single key:
* Assign the first action to the key as outlined above
* Move the mouse over the next action you wish to assign to the key
* Press the key *three* times
* Select "Assign <key> to this control and the other <number> control(s)
* Any number of actions may be assigned to a single key by repeating these steps

To change configurations for a different operator:
* Press the "Logout" button at the upper right corner of the operator screen
* Type the name of the new operator in the "Operator Login:" box

## Important Considerations when Assigning Hotkeys

1. Do *not* assign the spacebar as a hotkey.  Most operating systems treat the spacebar as a special key, and it
is not always possible for the scoreboard to override the default behavior.  Unexpected consequences can result
when both the scoreboard and the OS attempt to react to a spacebar press.

2. Hotkeys are case sensitive - "a" and "A" are different hotkeys, and may be assigned to different action.
One common use for this feature is to assign lower case keys to "Score +1" and "Trip +1" and the corresponding upper case keys to the inverse actions "Score -1" and "Trip -1".

3. In normal operation, the intended method of starting and stoping the clock is *always* to use
the commands at the top of the screen: "Start Jam," "Stop Jam," and "Timeout."  While the clocks can be manually
started and stopped using the keys at the bottom of the screen, this should only be used in special cases,
and with careful testing ahead of time.  It is not guaranteed that using the bottom keys to control the clocks
will work properly in all cases and in all views.

4. In a situation with multiple operators using the same computer, *always* log out and log back in as a different
user before changing hotkeys.  It is impolite and confusing to redefine the hotkeys for another operator.