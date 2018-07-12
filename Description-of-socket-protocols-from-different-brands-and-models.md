This page is intended to gather information on different sockets, similar to the existing [List of known devices](List_KnownDevices), but with more detail.

Please add information on your device to this page with the following details:

* Brand.
* Model (ideally with a link to the manufacturer and retailer).
* Photographs of the socket and remote (sometimes you can find them in the web, but do not just link them, upload the images here because the web is volatile).
* (if you are skilled) photographs of the inner parts... and describe the sender and receiver chipsets. (same thought about the web).
* If the sockets have it: a label with a number/identifier of socket set within the model.
* Codes of every button.

These two last items would help to figure out what each bit means (when other owners share also their data).

# Arlec RC210 AU/NZ 240V socket remote controlled power outlets

Sold at Bunnings in Australia and New Zealand as a three-pack (RC213) or one-pack (RC210):
* Three pack at Bunnings [New Zealand](https://www.bunnings.co.nz/arlec-white-remote-controlled-power-outlets-3-pack_p00327678) or [Australia](https://www.bunnings.com.au/arlec-remote-controlled-power-outlets-3-pack_p4331764).
* One pack at Bunnings [New Zealand](https://www.bunnings.co.nz/arlec-white-remote-controlled-power-outlet_p00327675) or [Australia](https://www.bunnings.com.au/arlec-remote-controlled-power-outlet_p4331763).
* Arlec appears to be a Bunnings brand, but the brand [has a website](https://www.arlec.com.au/).

The chip in the remote doesn't have any markings at all.

There don't appear to be any individual serial numbers on the sockets. It appears that the remote conrol is pre-programmed with 4 different fixed codes, and the individual sockets can be paired with any of those codes by pressing the button on the remote when the socket is powered on.

My particular remote control has the following 4 codes to turn the switches on, in addition to one that turns all switches on:

* A:   0111011011011000000011111001111000
* B:   0111011011011000000011011001110000
* C:   0111011011011000000010111001101000
* D:   0111011011011000000001111001011000
* All: 0111011011011000000001001001010100

To turn the switches off, the third to last bit is 1 instead of 0.

For example, to turn D on or off:
* On:  0111011011011000000001111001011000
* Off: 0111011011011000000001101001011100

The remote uses 32 data bits + 2 sync bits, but fortunately one of the sync bits is formatted like a data bit so you can send 33 data bits + 1 sync bit. You will need to modify the library to add this protocol:

```c++
{ 385, { 1, 17 }, { 1, 2 }, { 2, 1 }, false }
```

Since the last sync bit can be treated as a sync bit, omit it from the switch's address. For example, to switch A on and off:
```c++
mySwitch.send("011101101101100000001111100111100"); 
delay(1000); 
mySwitch.send("011101101101100000001110100111110"); 
delay(1000);
```