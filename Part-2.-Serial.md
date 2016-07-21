The Fona is just a bit tricky to setup with the Pi because it communicates with a serial connection (hence the UART pins, TX, RX). By default any Raspberry Pi uses its hardware serial pins for the kernel serial console, so this needs to be disabled.

[Adafruit's method](https://learn.adafruit.com/fona-tethering-to-raspberry-pi-or-beaglebone-black/setup) didn't work for me on the Zero (which didn't surprise me), so I poked around and figured out that it's super easy. All you need to do is edit the /boot/cmdline.txt file (use **sudo** if you receive a permissions error).
`nano /boot/cmdline.txt`
Remove _any_ reference to ttyAMA0 or ttySerial0. Save the file with Ctrl-X and reboot your Pi to apply the change.

To test the serial connection, we are going to install [PPP](https://ppp.samba.org/) and the serial console "screen":
`sudo apt-get update`

`sudo apt-get install ppp screen`
