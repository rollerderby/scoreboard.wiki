## Setting a custom background on the scoreboard ##

derbyscoreboard 0.1.x uses an image called scoreboard.jpg as the background of the window displayed on projector.

From 0.2.0 it uses a CSS gradient instead of the actual image. If you want to change the background to a specific image, you'll need to make some changes to the CSS to hard code in your image. 

Until this is fixed in a future release (bug link to be done), try these steps to configure an image as the background.

Edit the `html/views/scoreboard.css` file and comment out this section:

     #sbDiv {
       background: #222222;
       background: -moz-linear-gradient(top, #000000, #222222 50%, #777777 100%);
       background: -webkit-gradient(linear, 0 0, 0 100%, from(#000000),
     color-stop(50%, #222222), color-stop(100%, #777777));
     }

It will look like this after:

     /*
     #sbDiv {
       background: #222222;
       background: -moz-linear-gradient(top, #000000, #222222 50%, #777777 100%);
       background: -webkit-gradient(linear, 0 0, 0 100%, from(#000000),
     color-stop(50%, #222222), color-stop(100%, #777777));
     }
     */

then add this to under it.

     #sbDiv {
       background-image: url("/images/fullscreen/American Flag.jpg");
       background-size: 100% 100%;
     }

Of course replace the american flag image name with whatever image you want to use.

**Note:** the CSS "background-size" property may not be well supported in all browsers, especially in older Firefox releases. In this case you may have to use the "-moz-background-size" property in addition (or instead).
