***
**Caution:** The architecture of the frontend will significantly change in CRG 2025 and this page has not yet been updated to reflect this change.
***


All CRG frontend screens are web pages.  This tutorial constructs a simple example screen as an illustration of how to construct CRG frontend pages. It assumes you already have the latest CRG version installed on your computer.

The only Javascript add-on used by CRG is jQuery.  While it would certainly be possible to write a custom page without using it, because it is universally used by the existing CRG codebase, this tutorial will also employ it.  (Plus, it really DOES make things easier.)

While you can create the files for this tutorial anywhere on your computer, best practice would be the subdirectory of the /html/custom/ directory of your scoreboard installation that fits the purpose of the screen.

## HTML Template

In addition to basic HTML boilerplate, such as \<html\> and \<head\>, your HTML page must link, at a minimum, to two scripts.  One is "/json/core.js", which provides the basic scoreboard functionality, and the other is "/external/jquery/jquery.js", which provides a link to the version of jQuery bundled with CRG. In addition, we will link to "example.js", the file which contains our own Javascript.

### example.html

```html
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Strict//EN">
<html>
<head>
  <title>CRG Sample Page</title>

  <link rel="stylesheet" type="text/css" href="example.css">
  <script type="text/javascript" src="/external/jquery/jquery.js" ></script>
  <script type="text/javascript" src="/json/core.js"></script>
  <script type="text/javascript" src="example.js">

</head>

<body>
    <!-- Put stuff here -->
</body>

</html>
```

## CSS Template

You will note that the template above also links to "example.css", a CSS file used to style the page.  This tutorial won't talk much about CSS, because there's not much CSS unique to the scoreboard.  Any good online tutorial should be able to do a better job explaining the basics than we will here.

That said, if you are constructing a web page intended to be used as a broadcast overlay, there is one critical aspect to consider - the background color.  Some video systems prefer the background to be a solid color (often green).  Others prefer a transparent background.  Put one of these two lines in your CSS file to specify a background value in that case.

### example.css

```css
body { background-color: rgba(0,255,0,1); } /* Solid Green Background */
body { background-color: rgba(0,0,0,0); } /* Transparent Background */
```

## Javascript Template

The simplest model for a CRG frontend page is to have an "initialize" function, which runs each time the page is loaded or reloaded.  It is VERY IMPORTANT that you design your page to be able to work properly if the page reloads. If your design assumes that the page will be open and running throughout the game and can successfully do its job only if not interrupted, that's not a good choice.

In order to read any information from the scoreboard, or to react if a value changes, we MUST declare a "listener" for that function.  Even if the listener doesn't DO anything, we will not be able to read a value without an active listener.

This simple example declares a listener for just the value of the period clock.

### example.js

```javascript
$(initialize); // This line runs the "initialize" function when this file is run.

function initialize() {
    WS.Connect();
    WS.AutoRegister(); // These two lines must be present for this script to communicate with the scoreboard.

    WS.Register("ScoreBoard.CurrentGame.Clock(Period).Time")
}
```

## Displaying a Value

If you create the three files above in your "html/custom" directory, you will discover that they do absolutely nothing.  This is because the HTML file has no content, and the javascript file listens for the value of the period clock, but doesn't DO anything with it.

Let's fix both of those problems.

First, replace "<-- PUT SOMETHING HERE -->" with something.

Specifically, let's make a spot to display the period clock. As we go forward, don't erase the whole file! Just change the bits shown.

### example.html

```HTML
<body>
<div id="clock">30:00</div>
</body>
```

Now we have an area, called a "div" which we've given a unique identifier, `clock`.  If you are familiar with HTML, you know that "id" tags should not be repeated on a page. So if you make a second area, give it another name.

If you reload "example.html", you will find that the clock now reads 30:00!  This is probably correct, since you haven't started a game yet.  However, since it's static text, it will become increasingly inaccurate, by virtue of remaining unchanged.  Let's do something about that!

Right now, the period clock listener in our javascript doesn't DO anything - it just makes the value available if we want it.  Let's change that, and add a function that is executed every time the value changes.

### example.js

```javascript
WS.Register( "ScoreBoard.Clock(Period).Time", function(k,v) {
    $("#clock").html(v);
})
```

Well - that's a bit more complicated.  What does it mean?

The WS.Register command takes two arguments.  The first is the channel or channels to listen to.  The second is a function to execute any time one of the registered channels changes.  When the function is called, it is passed two values. `k` indicates which channel has changed. Since we are only listening to one channel here, `k` will always be `ScoreBoard.CurrentGame.Clock(Period).Time`. (For a complete documentation of the channels available in CRG see [[Websocket Channels]].)

`v` is the value that the channel has changed to. In this case, the period clock value.

So all the code inside the curly brackets will execute any time one of the monitored channels changes. What are we DOING with this information? In this case, we are changing a value on our web page!  `$("#clock")` is a selector in the jQuery add-on to javascript.  It means to do SOMETHING to every single element in the page with the id `clock`. (There should be only one.) It can also be used to search for GROUPS of items and change them all at once, but we're not going to do that here.

The aspect of `clock` we want to change is the value of the html contained within it, so we use the statement `$("#clock").html(v)` to change the value of the clock to `v`, which is the period time. Start your scoreboard program running, open the operator console and start the jam, then open "example.html" in your web browser.  You should see a rapidly changing number that makes _no sense at all!_

Oh right - the scoreboard stores the clock value in milliseconds.  Try this:

### example.js

```Javascript
    $("#clock").html(_timeConversions.msToMinSec(v));
```

That little bit of extra code should convert the time value to something human beings can read.

## Changing a Value

In order to use our screen to CHANGE something, we need a control of some sort.  How about a button?  Everyone likes buttons!

Let's add a button that will start a new jam, and another one which will call a timeout.  That way, we'll be able to see the effect on the period clock.

### example.html

```HTML
<body>
<div id="clock">30:00</div></br>
<button id="startjam">Start Jam</button>
<button id="timeout">Timeout</Button>
</body>
```

Right now, these buttons don't DO anything, because we haven't attached any code to them.

### example.js

```javascript
   $("#startjam").click(function() {
        WS.Set("ScoreBoard.CurrentGame.StartJam",true);
   }
```

This is more jQuery.  It looks for the element named `startjam` and sets it so that any time that element is clicked, it executes the function in the curly brackets.  `WS.Set` is a function that sets the channel specified first, to the value specified second.  In this case, we are sending a value of `true` to the channel `ScoreBoard.CurrentGame.StartJam`. If you reload "example.html" and then press "start jam", the period clock should start running. (If it's already running, go back to the operator screen and stop it first.)

Another way to execute code when a button is clicked is to put it in an external function.  You might want to do this if you are assigning multiple buttons to do the same task, or if you have several different tasks called sequentially by the same button.  Let's set up our timeout button that way.

### example.js

```javascript
$("#timeout").click(function() {
     startTimeout();
})

function startTimeout() {
     WS.Set("ScoreBoard.CurrentGame.Timeout", true);
}
```

Here we assign the "Timeout" button to call the function `startTimeout` whenever it is clicked.  The `startTimeout` function, in turn, actually tells the scoreboard to start a timeout.

## Conclusion

This tutorial illustrates the very basics of sending data to and from the scoreboard.  There are a LOT of things it doesn't cover: "What are all the channels I can read and set?" "How can I listen to multiple channels?" "How can I listen to channels with unspecified values, like skater numbers I don't know in advance?" "What is the fastest land animal in Australia?"  Hopefully, documentation for these and other topics will continue to grow over time. For now, try exploring some of the basic pages in the /html/views/ directory for more examples of front end pages.
