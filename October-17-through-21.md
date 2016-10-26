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

##10/19/16
The entire day was spent trying to figure the slave manager issue.
Juliet, Ixchel and I worked with Mr.Stewart to figure out if there
was an issue with the comm file or with the version of gen.py.

##10/20/16
We could not work on the code because Mr.Stewart was trying to figure
out the error with the slavemanager, but I helped set up for the 
open house during sixth. 

#Rings Code
```c++
#include "states.h"
#include <FlexyStepper.h>

namespace RINGS {
// NOTE: all of {setup, enter, loop, exit} are optional

const byte RESET_PIN=49;
const byte RED_HOMING_SENSOR = A6;//lone hoop homing pin.Should Move 90 degrees at most
const byte BLUE_LIMIT_SWITCH = A5;//light sculpture homing pin
const byte POWER_DRIVER = 9;
const byte POWER_RELAY = 58;

FlexyStepper redStepper;
FlexyStepper blueStepper;
const byte LEDS_PIN = 10;
int maxDistance = 140; //Research actual distance, and can't go full distance or else hits other ring
int speedinMillimeters = 20;
int accelerationInMillimeters = 10;
int bluePort = 1;
int redPort = 3;
const float speedInRps = 0.25;
const float speedInRpss = 0.25;
const int transmission = 4; 
const float offPosition = 0.125; //When the LEDs are off
const int microstepping = 8;

void setup() {
  pinMode(RED_HOMING_SENSOR, INPUT_PULLUP);
  pinMode(BLUE_LIMIT_SWITCH, INPUT_PULLUP); 
  pinMode(POWER_DRIVER, OUTPUT);
  pinMode(POWER_RELAY, OUTPUT);
  pinMode(RESET_PIN, INPUT_PULLUP);
  pinMode(LEDS_PIN, OUTPUT);
  digitalWrite(LEDS_PIN, HIGH);

  blueStepper.connectToPort(bluePort);
  blueStepper.setStepsPerMillimeter(25 * microstepping); //check microstepping(25 * microstepping)
  blueStepper.setSpeedInMillimetersPerSecond(speedinMillimeters);
  blueStepper.setAccelerationInMillimetersPerSecondPerSecond(accelerationInMillimeters);

events::moveBlueToHome();


  redStepper.connectToPort(redPort);
  redStepper.setStepsPerRevolution(200 * microstepping * transmission); //(200 * microstepping * transmission)
  redStepper.setSpeedInRevolutionsPerSecond(speedInRps);
  redStepper.setAccelerationInRevolutionsPerSecondPerSecond(speedInRpss);

  events::moveRedToHome();

  // do setup!
  // things like pinMode, configure steppers, etc.
}

void enter() {
events::moveBlueToHome;
events::moveRedToHome;

digitalWrite(POWER_DRIVER, HIGH);
digitalWrite(POWER_RELAY, HIGH);
  //called when state is entered

  // turn on steppers, maybe home steppers, etc.

}

void loop() {
//once we work on the UI, code for the dial will be put in here
}

void exit() {
  redStepper.disableStepper();
  blueStepper.disableStepper();

  digitalWrite(POWER_DRIVER, LOW);
  digitalWrite(POWER_RELAY, LOW);

  // called when state is exited
  // disable steppers, let gate up, etc.
}

// now you have to implement the various events

void events::moveBlueToHome () {
  blueStepper.enableStepper();
  blueStepper.moveToHomeInMillimeters(1,50,5000,BLUE_LIMIT_SWITCH);
  blueStepper.disableStepper();
}

void events::moveRedToHome() {
  redStepper.enableStepper();
  redStepper.moveToHomeInRevolutions(-1,1,1,RED_HOMING_SENSOR);
  redStepper.disableStepper();
}

void events::moveRedStepper() {
redStepper.enableStepper();
redStepper.moveToPositionInRevolutions(offPosition);
redStepper.disableStepper();
}

void events::moveBlueStepper() {
blueStepper.enableStepper();
blueStepper.moveToPositionInMillimeters(maxDistance * -1);
blueStepper.disableStepper();
}
}
```