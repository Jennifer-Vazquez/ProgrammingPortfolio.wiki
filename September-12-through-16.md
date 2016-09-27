```javascript
"use strict"; //This causes it to be executed in "strict" mode which prevents some unsafe syntax

function ControlPanelPneumaticArm() {
	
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
                                    windowWidth*0.2 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Lower Arm", // text on button
									attrs, // text attributes
									this.lowerArmAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.lowerArm); // Adds button "actor" to the scene
  
  this.moveToHighTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Move to High Tower", // text on button
									attrs, // text attributes
									this.moveToHighTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHighTower); // Adds button "actor" to the scene
  
  this.moveToLowTower = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Move to Low Tower", // text on button
									attrs, // text attributes
									this.moveToLowTowerAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToLowTower); // Adds button "actor" to the scene
  
  this.turnOnElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50, // y position
									200, // width of button
									100, // height of button
									"pink", // color of button
									"Electromagnet On", // text on button
									attrs, // text attributes
									this.turnOnElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOnElectromagnet); // Adds button "actor" to the scene
  
  this.turnOffElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.5 - 50, // y position
									200, // width of button
									100, // height of button
									"teal", // color of button
									"Electromagnet Off", // text on button
									attrs, // text attributes
									this.turnOffElectromagnetAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.turnOffElectromagnet); // Adds button "actor" to the scene
  
  this.moveToHome = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.7 - 50, // y position
									200, // width of button
									100, // height of button
									"white", // color of button
									"Home", // text on button
									attrs, // text attributes
									this.moveToHomeAction.bind(this), // action to call
									'rect'); // shape
  this.addActor(this.moveToHome);
  
_inherits(ControlPanelPneumaticArm, Scene); // NECESSARY, DO NOT FORGET - PUT AT END OF CONSTRUCTOR

///////////////////////////////// BUTTON SUB FUNCTIONS //////////////////////////////////


// Raises arm

ControlPanelPneumaticArm.prototype.raiseArmAction = function() {
  PNEUMATICARM.master.events.raiseArm(); 
}

// Lowers arm
ControlPanelPneumaticArm.prototype.lowerArmAction = function() {
  PNEUMATICARM.master.events.lowerArm();
}

// Moves arm to high tower
ControlPanelPneumaticArm.prototype.moveToHighTowerAction = function() {
  PNEUMATICARM.master.events.moveToHighTower();
}

// Moves arm to low tower
ControlPanelPneumaticArm.prototype.moveToLowTowerAction = function() {
  PNEUMATICARM.master.events.moveToLowTower();
}

// Turns on the electromagnet
ControlPanelPneumaticArm.prototype.turnOnElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOnElectromagnet(); 
}

// Turns off the electromagnet
ControlPanelPneumaticArm.prototype.turnOffElectromagnetAction = function() {
  PNEUMATICARM.master.events.turnOffElectromagnet();
}
ControlPanelPneumaticArm.prototype.moveToHomeAction = function() {
  PNEUMATICARM.master.events.moveToHome();
}
ControlPanelPneumaticArm.prototype.armDialAction = function(armDialPosition) {
	console.log("Curret value of Fslider is " + armDialPosition);
	manager.change(PNEUMATICARM.master.values.stepperPosition, armDialPosition);
	
}
```