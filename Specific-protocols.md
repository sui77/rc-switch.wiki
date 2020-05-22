I recently purchased a patio/ terace glass roof with automatic, electronic rollershutters from www.tuinmaximaal.nl. The vendor of the rollershutters is Gumax and they did not offer any integration into smart home. I have been using this series of articles to identify the protocol and codes to open, close and halt the rollershutters. Below some bullet points to consider when you are in the same situation

* Gumax/ Tuinmaximaal uses a 65 bit code so you will need to amend the RCSwitch library (.h and .cpp) as described by Martin but with the RCSWITCH_MAX_CHANGES to 130 but in addition
* You will need to change RCSwitch.cpp to use an long long 1 integer(1LL) for the bit shift mechanism, see below

        In this function
        `void RCSwitch::send(unsigned long long code, unsigned int length) {`
        Change this line
        `if (code & (1L << i))`
        to this line
        `if (code & (1LL << i))`


* Following codes applied for my Gumax control:

1. Close all roller shutters (CC on the remote):

        Binary: 10100011011010101011100011001001111111111111111101000011001011001

        Decimal: 23550854706872878681

1. Halt all roller shutters (CC on the remote):

        Binary: 10100011011010101011100011001001111111111111111100100011000011001

        Decimal: 23550854706872862233

1. Open all roller shutters (CC on the remote):

        Binary: 10100011011010101011100011001001111111111111111100001011111101001

        Decimal: 23550854706872850409

* Use the send function with the decimal value and the length to send the code: `mySwitch.Send(23550854706872850409,65);`
* Following protocol worked for me

        static const RCSwitch::Protocol customprotocol = { 296, {  17, 2 }, {  1, 2  }, { 2 , 1 }, false };

        mySwitch.setProtocol(customprotocol);

        mySwitch.setRepeatTransmit(15);

        // Open CC (all)

        // 10100011011010101011100011001001111111111111111100001011111101001

        mySwitch.send(23550854706872850409,65);
