#Student Logs

##10/17/16
My group and I finalized the Rings code, making sure that 
everything worked properly. After officially completing the
code, we moved onto the SpinnyLifter code. The original code 
just had a homing call, however, the port was a number we didn't
think was correct, so we spent some time trying to figure out 
why it was a certain number, so we changed it to a port that over
lapped the rings code which obviously doesn't work because then
there is mysterious movement in the rings state. We finally figured 
out that the SpinnyLifter was connected to a different port on a 
different board which was connected by a rainbow strip.

##10/18/16
This entire day was spent trying to figure out why the code was 
not matching what actually happened. So the problems were in the
actual hardware. There was a missing fuse which meant that there 
was not 24 volts going to a certain part of the board. We thought
this was the problem but with further investigation, only port 4 
was responding to our code, which lead us to think there was more 
hardware issues. 