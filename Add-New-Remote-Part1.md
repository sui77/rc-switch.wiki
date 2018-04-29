# Adding a new Remote
Before you start adding support for your device to the library there are some checks to make: Run the Example receiver programs (Receive Demo Simple and Receive Demo Advanced) that come with the RCSwitch library examples. If you get no output it is worth checking a few common concerns.

## Common Concerns when you start off with RF remote and RCSwitch
1. I've had a cheap wireless doorbell that was not recognised by the sample receiver programs. I was using a cheap receiver without a crystal. I ran the first reception test with a crystal-based receiver the WL101-341/331 and the sample receiver would now detect the transmission!
2. Upgrade antenna on the receiver and transmitter boards. You can purchase the antenna. You must get the ones for 433mHz or 315mHz they are different! You can make one in a few minutes using a bit of wire! See this article http://forum.elektor.com/download/file.php?id=2428034&sid=e5435be69d352a5ba6e669d3b676cd25 or this post http://www.instructables.com/id/433-MHz-Coil-loaded-antenna/
3. Check the Power you are supplying to the receiver board and the transmitter some are 3.3V others 5V so check this!
4. I tend to use the really cheap units for my project - I buy 10 transmitter/receiver pairs for $2.50 on AliExpress / eBay. I and I have some of the more expensive 3.3v boards and some crystal based boards like the WL101-341/331. 
5. As with all electronic / computer work check that the receiver/transmitter boards are working. It's not unknown to get a duff board or damage a good one by wiring it wrong! So buying a batch of the cheap ones makes sense!
6. Try ALL the RF remote you have in your house, even ones that you do not want to automate. This will let you validate you have working hardware and software, even if its just a simple receiver.
7. Open up the remote for your device and look for parts labelled 433mHz (stickers, chips, PCBs) or 315mHz. Most units are 433mHz and can be decoded using the standard library. If you have 315mHz unit just change the hardware the software is the same.

## Grabbing Codes for your Unsupported Remote
If you have a remote that is not recognised by RCSwitch and you have checked through each of the concerns above, it may be your remote uses a protocol that is not supported by RCSwitch. This section will explain how to add support for your device to the library its a 2 stage process

* Part1: Grab the codes, decode 
* Part2: Updating the library to add your new protocol & check it works correctly with your new remote



