```javascript
“use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanel() {
	
  /////////////////////////////// BASIC SETUP ///////////////////////////////
	
  Scene.call(this); //Necessary for all custom scenes calls the default Scene constructor
  
  attrs = {size:25, leading:25}; //Redefining the size of text for smaller text fields
  
  //Setting maximum variables
  this.maxDistance = 200;
  
  //Creating the colorful "Mondrian" border and adding it to the scene
  this.bgBorder = new BackgroundBorder();
  this.addActor(this.bgBorder);
  
  //Creating and adding the HomeButton and giving it the homeAction defined in sketch.js
  this.homeButton = new HomeButton(homeAction);
  this.addActor(this.homeButton);
  
  //Creating and adding the title text
  this.title = new Label(windowWidth/2, windowHeight*0.16, "Control Panel", {size:70, leading:50});
  this.addActor(this.title);
  
  /////////////////////////////// BUTTONS /////////////////////////////////
  
  // Create custom buttons to add to scene using "Textbutton" constructor
  // function TextButton(x pos, y pos, width, height, bgColor, text, textattrs, action, shape, nudge) {
  
  this.raiseArm = new TextButton(
                                    windowWidth*0.2 - 100, // x position
                                   windowHeight*0.3 - 50, // y position
                                   200, // width of button
                                   100, // height of button
                                   "pink", // color of button
                                   "Raise Arm", // text on button
                                   attrs, // text attributes
                                   this.raiseArmAction.bind(this), // action to call
                                   'rect'); // shape
  this.addActor(this.raiseArm); // Adds button "actor" to the scene
  
  this.lowerArm = new TextButton(
                                    windowWidth*0.2 - 100,
                                   windowHeight*0.5 - 50, 
                                   200, 
                                   100, 
                                   "teal", 
                                   "Lower Arm", 
                                   attrs, 
                                   this.lowerArmAction.bind(this), 
                                   'rect'); 
  this.addActor(this.lowerArm); 
  
  this.moveToHighTower = new TextButton(
                                    windowWidth*0.5 - 100, 
                                   windowHeight*0.3 - 50, 
                                   200, 
                                   100, 
                                   "teal", 
                                   "Move to High Tower", 
                                   attrs, 
                                   this.moveToHighTowerAction.bind(this), 
                                   'rect'); 
  this.addActor(this.moveToHighTower); 

  this.moveToLowTower = new TextButton(
                                    windowWidth*0.5 - 100, 
                                   windowHeight*0.5 - 50, 
                                   200, 
                                   100, 
                                   "pink", 
                                   "Move to Low Tower", 
                                   attrs, 
                                   this.moveToLowTowerAction.bind(this),
                                   'rect'); 
  this.addActor(this.moveToLowTower); 
  
  this.turnOnElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, 
                                   windowHeight*0.3 - 50, 
                                   200, 
                                   100, 
                                   "pink",
                                   "Electromagnet On",
                                   attrs,
                                   this.turnOnElectromagnetAction.bind(this), 
                                   'rect'); 
  this.addActor(this.turnOnElectromagnet);
  
  this.turnOffElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100,
                                   windowHeight*0.5 - 50,
                                   200,
                                   100,
                                   "teal",
                                   "Electromagnet Off",
                                   attrs,
                                   this.turnOffElectromagnetAction.bind(this),
                                   'rect');
  this.addActor(this.turnOffElectromagnet);
  
  this.moveToHome = new TextButton(
                                    windowWidth*0.5 - 100,
		       windowHeight*0.7 - 50,
		       200,
		       100,
		      "white",
		      "Home",
		       attrs, 
		       this.moveToHomeAction.bind(this), 
		       'rect'); 
this.addActor(this.moveToHome);
 }

_inherits(ControlPanel, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////

// Raises arm
ControlPanel.prototype.raiseArmAction = function() {
  PNEUMATICARM.master.events.raiseArm();
}

// Lowers arm
ControlPanel.prototype.lowerArmAction = function() {
  PNEUMATICARM.master.events.lowerArm();
}

// Moves arm to high tower
ControlPanel.prototype.moveToHighTowerAction = function() {
  PNEUMATICARM.master.events.moveToHighTower();
}

// Moves arm to low tower
ControlPanel.prototype.moveToLowTowerAction = function() {
  PNEUMATICARM.master.events.moveToLowTower();
}

// Turns on the electromagnet
ControlPanel.prototype.turnOnElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOnElectromagnet(); 
}

// Turns off the electromagnet
ControlPanel.prototype.turnOffElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOffElectromagnet();
}
ControlPanel.prototype.moveToHomeAction = function() {
  PNEUMATICARM.master.events.moveToHome();
}

//This happens when the tablet event finishedAction() is called by the Arduino
//It simply resumes the scene
ControlPanel.prototype.finishedAction = function() {
  stage.resume();
}
```