Time to test out our new way to access the internet!

Make sure that you've unplugged any WiFi dongles so that you aren't accidentally seeing internet traffic from something other than the Fona. For this, you might need to hook your Zero up to a screen or monitor and use a bluetooth keyboard/mouse.

To turn on the Fona PPPD connection, run:

`sudo pon fona`

You won't see any response, so if you want to check on PPPD (after you've let it run for a couple seconds), use:

`cat /var/log/syslog | grep pppd`

Important pieces of information to look for after using the above command are "Connect: ppp0 <--> /dev/ttyAMA0", "PAP authentication succeeded", and a list of IP addresses. The Fona's red LED will also go from a periodic blink to a rapid blink.

If PPPD doesn't seem to be working, you can further debug by looking at the chat command log:

`cat /var/log/syslog | grep chat`

It should give you an indication of what might be wrong, which is the first step to debugging! If problems persist, it might be provider specific - be sure to check their GPRS and PPP configuration info.

If there were no errors and the red LED is going strong, you've got a connection! Check for the ppp network interface with:

`ifconfig`

You should see a **ppp0** interface. If you don't, check on PPPD again.

You can test if your connection is working by pinging Google:

`ping google.com`

Sometimes I get a permissions error - if you do too, just add **sudo** to the front. You should start seeing bytes come in - congratulations, you're internet ready!

> Note: If you have issues with pinging, [Adafruit has good troubleshooting suggestions](https://learn.adafruit.com/fona-tethering-to-raspberry-pi-or-beaglebone-black/usage).

> Second Note: If you want to start PPPD on boot, you can also find how to do that in [Adafruit's tutorial](https://learn.adafruit.com/fona-tethering-to-raspberry-pi-or-beaglebone-black/usage). It's not necessary for this project, though.

[<< Part 3: Cellular Setup](Part-3.-Cellular-Setup) - [Part 4: Reading from the GPS >>](Part-4.-Reading-from-the-GPS)