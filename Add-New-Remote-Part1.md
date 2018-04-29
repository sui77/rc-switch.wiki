# Adding a new Remote, Before you start
Before you start adding support for your device to the library there are some checks to make: Run the Example receiver programs (Receive Demo Simple and Receive Demo Advanced) that come with the RCSwitch library examples. If you get no output it is worth checking a few common concerns.

## Before you Start, Checklist
1. I've had a wireless doorbell not recognised by the sample receiver program. The 433mHz receiver I had did not have a timer crystal. I reran the "receive demo simple" example with a crystal-based receiver the WL101-341/331 and the sample receiver would now detect the transmission correctly. The problem was that the timer on my receiver was not precise enough to receive & decode the signal.
2. Upgrade antenna on the receiver and transmitter boards. You can purchase the antenna. You must get the ones for 433mHz or 315mHz they are different! You can make one in a few minutes using a bit of wire! See this article http://forum.elektor.com/download/file.php?id=2428034&sid=e5435be69d352a5ba6e669d3b676cd25 or this post http://www.instructables.com/id/433-MHz-Coil-loaded-antenna/ Many boards come without an antenna and their range can be very limited just a few cms or less. If you have problems receiving a signal using an antenna. For transmission, an antenna can extend the range from within a single room to entire floors of a house the difference is significant
3. Check the Power you are supplying to the receiver board and the transmitter some are 3.3V others 5V so check this! The current requirements for receiver and transmitter are very low so that is not likely to be a problem.
4. I tend to use the really cheap units for my project - I buy 10 transmitter/receiver pairs for $2.50 on AliExpress / eBay. I have some of the more expensive 3.3v boards and some crystal based boards like the WL101-341/331 useful for edge cases.
5. As with all electronic / computer work check that the receiver/transmitter boards are working. It's not unknown to get a duff board or damage a good one by wiring it wrong! So buying a batch of the cheap ones makes sense!
6. Try ALL the RF remotes you have in your house, even ones that you do not want to automate. This will let you validate you have working hardware and software, even if its just the example simple receiver.
7. Open up the remote for your device and look for parts labelled 433mHz (crystals, stickers, chips, PCBs) or 315mHz. Most units are 433mHz and can be decoded using the standard library. If you have a 315mHz unit change the hardware the software is the same. Check the packing/instructions and look online for your model to see what the specification of the transmitter is.

## Grabbing Codes for your Unsupported Remote
If you have a remote that is not recognised by RCSwitch and you have checked through each of the concerns above, it may be your remote uses a protocol that is not supported by RCSwitch. This section will explain how to add support for your device to the library its a 2 stage process

* Part1: Grab the codes, decode 
* Part2: Updating the library to add your new protocol & check it works correctly with your new remote

# Adding a new Remote

1. Capture your codes with this: https://github.com/sui77/SimpleRcScanner
2. The program counts down grabs a sample, output the sample over serial, then resamples.
3. Watch the countdown on the serial output.
4. When it gets to 2 press and HOLD the button you are sampling.
5. Keep the button depressed until the sample timings appear on the serial output.
6. Repeat this process a few times, at least 3 times for each button.
7. After this, you will have 3 samples from the Serial Output for each button on your remote. 
8. In a spreadsheet Enter the Button name and past the serial samples. Label this sheet as RAW DATA.
9. Goto http://test.sui.li/oszi/ and past in the 3 samples you have for the first button. You can copy the data from your "RAW DATA" Spreadsheet. As you do this 3 graphs will appear on the web page.
![image](https://user-images.githubusercontent.com/24481030/39101266-1fd35cf0-468f-11e8-8755-1f9a02f3a3be.png)


