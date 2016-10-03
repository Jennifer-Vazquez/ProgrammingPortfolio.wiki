#Student Logs

##9/12/16
Today I listened to a lecture about UI. 
I completed the pneumatic arm code since there was small
errors that could not make the code run properly, but Ixchel, Juliet,
I fixed it.

##9/13/16 
I relearned how to use Git CMD to push my updated text file to git. 
I also commented my code for the pneumatic arm, and also refined it to
make it more clear and organized. Then I reviewed my 
performance review sheet with Mr.Stewart. 

##9/15/16
I worked on the UI for the pneumatic arm. I also learned how to change
the colors of the buttons to colors that were not technically defined in 
that file. 

##9/16/16
I worked on the UI for the arm, and made sure that each button did what
it was suppose to do. I had a lot of trouble uploading new code, but Ian
helped me with that.

#Pneumatic Arm Code
```C++
//////////////////////////////////////////////////////////
//                   Pneumatic Arm Code                 //
//                   by Jennifer Vazquez                //
//                   September 9, 2016                  //
//////////////////////////////////////////////////////////

#include "FlexyStepper.h"
#include "RCServo.h"
#include "states.h"

namespace PNEUMATICARM {
FlexyStepper armStepper;
RCServo electromagnetServo;

const int microstepping = 4;
const int transmission = 2; // output of arm has 2:1 transmission ratio
const float speedInRps = 0.25; // uses const float becuase it's a decimal
const float speedInRpss = 0.25;
const float highTowerAngle = 86/360.0; // the angle of the high tower in relation to the home position
const float lowTowerAngle = 146/360.0; // the angle of the low tower in relation to the home position
const int armMotionDelay = 1500;
const int electromagnetDelay = 2000;

const byte SHORT_SENSOR_PIN = 27;
const byte TALL_SENSOR_PIN = 26;
const byte HOME_SENSOR_PIN = 29;
const byte ELECTROMAGNET_PIN = 28;
const byte armPiston = 3;
const byte connectPortPin = 2;
float dialValue;
bool moving = false; // bool is used for true or false statments

void setup() {
  // put your setup code here, to run once:
  pinMode(armPiston, OUTPUT);
  armStepper.connectToPort(connectPortPin);
  armStepper.setStepsPerRevolution(200 * microstepping * transmission);
  armStepper.setSpeedInRevolutionsPerSecond(speedInRps);
  armStepper.setAccelerationInRevolutionsPerSecondPerSecond(speedInRpss);
  armStepper.disableStepper();
  electromagnetServo.connectToPin(ELECTROMAGNET_PIN, 1000, 2000, 0.0);
  pinMode(SHORT_SENSOR_PIN, INPUT_PULLUP);  //allows the short sensor pin to work 
  pinMode(TALL_SENSOR_PIN, INPUT_PULLUP);  
  pinMode(HOME_SENSOR_PIN, INPUT_PULLUP);
  pinMode(HOME_SENSOR_PIN, INPUT_PULLUP);
  armStepper.enableStepper();
  events::moveToHome();
  armStepper.setCurrentPositionInRevolutions(0.0);
  // set our limit switches/proximity sensor pinModes
  

  
  


}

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


void events::moveToHome() {
  // if the arm is down by default, lift it before moving
  
  armStepper.moveToHomeInRevolutions(-1, speedInRps, 1, HOME_SENSOR_PIN); //position where the arm always starts

}

void moveArmInRevolutions(float revolutions) //not a solid number, float revolutions could be highTowerAngle, lowTowerAngle
{
  
  armStepper.moveToPositionInRevolutions(revolutions);
}

void events::raiseArm() {
  digitalWrite(armPiston, LOW);
}

void events::lowerArm() {
  digitalWrite(armPiston, HIGH);
}

void events::turnOnElectromagnet() {
  electromagnetServo.setServoPosition(-1);
  
}

void events::turnOffElectromagnet() {
  electromagnetServo.setServoPosition(0);
}

void events::moveBallFromLowToHighTower() {
  events::moveToHome(); 
  moveArmInRevolutions(lowTowerAngle);
  delay(armMotionDelay);
  events::lowerArm();
  events::turnOnElectromagnet();
  delay(electromagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  turnOffElectromagnet();
  events::raiseArm();
  moveArmInRevolutions(0);
  delay(armMotionDelay);
 
  
}

void events::moveBallFromHighToLowTower() {
  events::moveToHome(); 
  events::raiseArm();
  moveArmInRevolutions(highTowerAngle);
  events::lowerArm();
  turnOnElectromagnet();
  delay(electromagnetDelay);
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(lowTowerAngle);
  events::lowerArm();
  delay(armMotionDelay);
  events::turnOffElectromagnet();
  events::raiseArm();
  delay(armMotionDelay);
  moveArmInRevolutions(0);
  delay(armMotionDelay);
  
}

void events::moveToHighTower(){
  events::raiseArm();
  moveArmInRevolutions(highTowerAngle);
}
void events::moveToLowTower(){
  armStepper.enableStepper();
  events::raiseArm();
  moveArmInRevolutions(lowTowerAngle);
}


void exampleOfMovementWhileDoingOtherThings() {
  //armStepper.setupMoveInRevolutions(0.5);
  while(!armStepper.motionComplete()) {
    armStepper.processMovement();
    digitalWrite(armPiston, HIGH);
  }
  
}
}
```
#Pneumatic Arm UI code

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
									windowHeight*0.5 - 50,									200,
									100,
									"pink",
									"Move to Low Tower",
									attrs,
									this.moveToLowTowerAction.bind(this),
									'rect');
  this.addActor(this.moveToLowTower); 

  this.turnOnElectromagnet = new TextButton(
                                    windowWidth*0.8 - 100, // x position
									windowHeight*0.3 - 50,
									200,
									100,
									"pink",
									"Electromagnet On",
									attrs,
									this.turnOnElectromagnetAction.bind(this),									'rect'); 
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
  this.addActor(this.turnOffElectromagnet); // Adds button "actor" to the scene
  
  this.moveToHome = new TextButton(
                                    windowWidth*0.5 - 100, // x position
									windowHeight*0.7 - 50,
									200,
									100, 
									"white", 
									"Home", 
									attrs, 
									this.moveToHomeAction.bind(this), 
									'rect'); 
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

```