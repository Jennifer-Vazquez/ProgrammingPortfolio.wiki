#Student Logs

##9/19/16
I made a wiki page on Github in order to upload code, pictures, and 
videos. I started on the motion machine UI code, I set up all the buttons 
to their corresponding function. Later in the day, I had problems with 
my documents, so I could not save any new code; however, I thought
about the new changes I wanted to do, like add an new function for turning
off the stairs.

##9/20/16
Today I added my new function that turned off the stairs, and tested my 
code, which worked. I had some problems with linking the different files 
together, but I was able to fix some on my own, with minimal help. 
I also helped my friends with any errors they got on their UI code.

##9/22/16
I combined the Pneumatic Arm and Motion Machine UI. I had to resize the 
the words to fit on the button. I added a speedometer in order move the arm 
while the dial is being moved. 

##9/23/16
I was able to finish the dial but it was a little bit janky with the
movement, so I had to fix that, but nonetheless it ended up 
working perfectly with the arm.

#Dial Code for Pneumatic Arm
In UI:
```javascript
var wheelSize = 275;
 this.dial = new Speedometer(windowWidth*0.2 - wheelSize/2, windowHeight*.77 -                              wheelSize/2, wheelSize, wheelSize, this.armDialAction.bind(this), 0, 1, 135, 45);
    //function Speedometer(x, y, width, height, onChange, deadZoneSize, scaler, minAngle, maxAngle)
this.addActor(this.dial);
this.speedLabel = new Label(windowWidth*0.3, windowHeight/2 + 150, "Revolutions:\n" + this.dial.posVal + "RPS", attrs);
 //this.addActor(this.speed);
  this.addActor(this.speedLabel);

Calls Function in UI:
ControlPanelPneumaticArm.prototype.armDialAction = function(armDialPosition) {
	console.log("Curret value of Fslider is " + armDialPosition);
	manager.change(PNEUMATICARM.master.values.stepperPosition, armDialPosition);
	
}
```

In hardware:
```c++
void loop() {
	
	// Input from UI dial goes from 135 to 405
	// therfore we did ...
 if(stepperPosition.changed){
  dialValue = stepperPosition.value; 
  dialValue = (dialValue-135.0)/270.0;
  armStepper.setTargetPositionInRevolutions(dialValue);
  stepperPosition.changed = false;
 }
  armStepper.processMovement();
	
}
```
![Pneumatic Arm DIal](Desktop/Pneumatic Arm Dial)
[Pneumatic Arm Dial Video](https://youtu.be/ZqZp46rF3f8)