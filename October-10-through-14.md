#Student Logs

##10/10/16
I looked at the Console 14 code, which had almost nothing. 
And what it did have, it was very messy and inefficient and
required more work. We uploaded code to the console to see 
if anything works because there was UI made for the console 
but it didn't make anything move. 

##10/11/16
My group and I tried to figure out the Rings State because
it was the only one with code. However we had trouble uploading
to the board because it gave us an error that AMIB2(our main board) 
was not the master. 

##10/13/16
My group and I decided to take the Rings out of its position to 
take a closer look at the hardware, to make sure everything was 
connected; not everything was connected, so that's why the code 
was not matching with the actual movement. Once we made sure that
all the pins were connected, we uploaded the code and it was working
a lot better, it was homing properly. The original code had a weird
calling, which didn't make sense with what we were doing, so my group 
and I are decided to change the naming, and use different callings 
(ex. redStepper.moveInMillimeters(2000); rather than what they originally
had) We made two new events: moveRedToHome, moveBlueToHome.    

##10/14/16
First my group and I decided to make variables so the code can be a lot
cleaner, and we also changed the callings to a more reasonable call because
what was originally in the code did not make sense to my group. My group and I 
worked making the homing function properly work. Then we added new functions 
that move the lights closer to the ring, and one that makes the ring spin 90
degrees from it's home position. Our function to move the blue ring worked 
after we took note of the microstepping. However, the lights moved the wrong 
way, so on Monday we will investigate that.