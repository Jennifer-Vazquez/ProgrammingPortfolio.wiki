#Student Logs

##9/26/16
I included the console opening scene and the instructions scene into
my UI. I attempted to print the value of the dial on the scene, however
it was defined with 0 so changing it wasn’t doing anything. The 
mentor told me that he would do more research on how to properly 
do the dial value, so I decided to move onto the slider for the Motion
Machine.

##9/27/16
I completely the Motion Machine slider code. I tested it and it 
wasn’t running smoothly so I changed steedystepper, to flexystepper
which should make it run better. However, when I tested it once again
with the new changes, the cart would stop in the middle of the ramp
then continue to it’s destination. The mentor told me that my code should
be working, that he had seen the exact code I had with other students, so I
was told to move on. 

##9/28/16
I worked on the admin button for the majority of the day. It was 
giving me errors with the BCSketch because I needed to add that in 
order to include the admin button.

##9/29/16
I was able to fix the issue I had with the BCSketch and which allowed
me to include the admin button with no errors. I also finished the 
info button for the Motion Machine and Pneumatic Arm. Then finally
I got screenshots of the CAD Motion Machine and Pneumatic Arm. 

##9/30/16 
I attempted to include the demo scene, it was a little bit confusing
because I needed to make new functions in my sketch file; however, 
I was able to complete the demo scene for the Motion Machine and Pneumatic
Arm. I cleaned up my UI, making little changes like which screen
it transitions to when the home button is pressed.

#UI Slider Code 
```javascript
  var fixedSliderSize = windowWidth*0.5; 
  this.fixedPositionSlider =  new Slider(
                           windowWidth*0.15, // x position
                           windowHeight*0.70, // y position
                           fixedSliderSize, // size of slider
                           0, // min value of slider
                           229, // max value of slider
                           0, // default value of slider
                           this.fixedChangePosition.bind(this)); // action to call on slider change
  this.fixedPositionSlider.sliderImage(logo); // "sliderImage" sets the image of the knob of the slider object
  this.addActor(this.fixedPositionSlider); // adds slider to scene

  
  // Label adds text to a scene
  // function Label(x pos, y pos, text, textattrs, width, height) 
  this.fixedSlideLabel = new Label(
                       windowWidth*0.38, // x position
                       windowHeight*0.7, // y position
                       "Position\n\n0mm                                         200mm", // text
                       {size: windowWidth*0.03, leading: windowHeight*0.09}); // text attributes
  this.addActor(this.fixedSlideLabel); // adds text to scene

Calls Function
ControlPanelMotionMachine.prototype.fixedChangePosition = function(sliderValue) {
	console.log("Current value of slider" + sliderValue);
	manager.change(MOTIONMACHINE.master.values.stepperPosition, sliderValue);
}
```
[Motion Machine Slider Video](https://youtu.be/qtewvOr2G_k)