## Multiple computer setup ##

What you will need:

* "Server" (Any computer) running derbyscoreboard
* Laptop to manage the scoreboard
    (These may be the same computer)
* Phones/Tablets/other devices for different NSOs to manage
* Wireless Access Point or Switch

Nice to have:

* Mice for all laptops used
* A UPS (Uninterruptable Power Supply) on any computer without a battery built in
* A spare router or server! (in case the magic smoke comes out)

## Server setup ##

This computer should have derbyscoreboard set up following the [Single computer setup] guide.

Connect your "server" computer to the network and note it's internal IP address. This will typically be 192.168.x.x. For the other computers/devices, connect them to the same network and point their web browsers to `http://192.168.x.x:8000/` (replacing the x's with the server's IP address).  Note that if you somehow try to run 'start.html' it _will not work_, as that explicitly assumes you're running it on the local machine. Type the address in with the :8000.

## Networking ##

In order to use the mobile website or a second laptop, you'll have to set up a local network (wireless if you intend to use a smartphone, wired or wireless for just multiple computers). It's highly recommended that you *don't* use a rink's/venue's public wifi. (For a number of reasons - congestion and security being the leading two)

be sure to use WPA2 in order to ensure that fans/skaters/etc aren't able to connect to the network and tamper with the scoreboard.

You should find documentation specific to the operating system of your device(s) for instructions on configuring the networks.

Note that most Wireless Access Points have a 'DHCP Server' option - if it does, you should turn that on, as that will then authoritatively assign network addresses to all the computers on the network.  If you're using a purely cabled network, then you'll need to either manually assign IP addresses to all the computers.
