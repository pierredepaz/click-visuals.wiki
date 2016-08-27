## Network configuration


Whenever you set up the installation in a new space (i.e. with a new WiFi network), follow these steps:

1. Find out you IP address on the main computer (the one from which you open the visuals windows), by going to:

`System Preferences > Network`

and write down this IP address:

![your network IP](http://pierredepaz.net/click-network-1.png)

2. Copy and paste that IP address in the following locations:
* controller.js (line 1)
* listener.js (line 1)
* listener-2.js (line 1)

`var socket = io.connect('localhost');`

would become:

`var socket = io.connect('http://X.X.X.X');`
<br>
<br>

3. Connect to the main page by typing that IP address (`X.X.X.X`) in the URL bar of your other device's browser.
<br>

(if you're only testing on your local machine, then you can switch back to localhost.)


[tada!](https://www.youtube.com/watch?v=dQw4w9WgXcQ)