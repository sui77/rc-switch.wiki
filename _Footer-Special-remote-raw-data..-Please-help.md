I made it working with my Gumax, but had some issues. The long long is 64 bit and the actual bitstream from the remote is 65. For me some codes worked and some it did not as the MSB (bit 65) was random (50% change).
I made a quick and dirty fix as the MSB on my remote was always a one. I changed RCSwitch.cpp and send aways a one when the counter is at 64 (bit nr 65). It is not a really professional solution but it works for me:

if (i == 64) this->transmit(protocol.one);

RCSwitch.cpp line 510:

`for (int nRepeat = 0; nRepeat < nRepeatTransmit; nRepeat++) {
    for (int i = length-1; i >= 0; i--) {
      if (i == 64)
	   this->transmit(protocol.one);  
      else if (code & (1LL << i))
        this->transmit(protocol.one);
      else
        this->transmit(protocol.zero);
    }
    this->transmit(protocol.syncFactor);
}
`