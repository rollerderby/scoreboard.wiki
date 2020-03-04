This page still refers to Version 3
***

An image called scoreboard.jpg is used as a CSS gradient for the background of the scoreboard display. If you want to change the background to a specific image, you'll need to make some changes to the CSS.

Edit `html\views\scoreboard.css` file and comment out this section:

     #sbDiv {
       background: #222222;
       background: -moz-linear-gradient(top, #000000, #222222 50%, #777777 100%);
       background: -webkit-gradient(linear, 0 0, 0 100%, from(#000000),
     color-stop(50%, #222222), color-stop(100%, #777777));
     }

After the edit, it should look like this:

     /*
     #sbDiv {
       background: #222222;
       background: -moz-linear-gradient(top, #000000, #222222 50%, #777777 100%);
       background: -webkit-gradient(linear, 0 0, 0 100%, from(#000000),
     color-stop(50%, #222222), color-stop(100%, #777777));
     }
     */

Add this underneath, replacing YOURIMAGE.JPG with your image file name:

     #sbDiv {
       background-image: url("/images/fullscreen/YOURIMAGE.JPG");
       background-size: cover;
     }

Note that the CSS "background-size" property may not be well supported in all browsers, especially in older Firefox releases. In this case you may have to use the "-moz-background-size" property in addition (or instead).