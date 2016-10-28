#Student Logs

#10/24/16
My group and I got the spinny lifter working, we got it 
to spin a certain amount of revolutions but we couldn't completely
finish because we need more sensors. We wanted to include
the piston with the spinny lifter however, the air flow wasn't
connected properly, the wiring was backwards, and the piston
was too tight, which made it shoot up really fast. My group and 
I split up to get more work done, so Dalton and I are working on the 
coding and hardware and Ixchel and Juliet are working on the 
UI.

#10/25/16
Today, Dalton and I tried to add the sensors in the code, but the 
home sensor at the bottom of the spinny lifter wasn't working properly.
This led us to believe that the sensor was broken, Mr.Stewart told us
that maybe it was not getting any current; However, when we connected 
a different sensor it was getting current through it. 

#SpinnyLifter Code
```c++
#include "states.h"
#include <FlexyStepper.h>

namespace SPINNYLIFTER {

// NOTE: all of {setup, enter, loop, exit} are optional
const byte BALL_LIFTER = 9;
const byte SPINNY_HOME_PS = 24;
const byte SPINNY_EXIT_PS = 25;
const byte SPINNY_LIFTER_PS = 23;
const byte PASSIVE_EXIT_PS = 26; //blue and yellow 

//includes ball lifter

FlexyStepper spinnyStepper;
int spinnyPort = 1;

const int microstepping = 8;
const float transmission = 3.2;
/*void startMovement():
  digitalWrite(   )*/


void setup() {
  // do setup!
  // things like pinMode, configure steppers, etc.
  pinMode(SPINNY_HOME_PS, INPUT_PULLUP);
  pinMode(SPINNY_EXIT_PS, INPUT_PULLUP);
  pinMode(SPINNY_LIFTER_PS, INPUT_PULLUP);
  pinMode(PASSIVE_EXIT_PS, INPUT_PULLUP);
  pinMode(BALL_LIFTER, OUTPUT);
  
  spinnyStepper.connectToPort(spinnyPort);
  spinnyStepper.enableStepper();
  spinnyStepper.setStepsPerRevolution(200 * microstepping * transmission);
  spinnyStepper.setSpeedInRevolutionsPerSecond(1);
  spinnyStepper.setAccelerationInRevolutionsPerSecondPerSecond(0.1);
  spinnyStepper.moveToHomeInRevolutions(-1, 1, 1, SPINNY_HOME_PS);


}

void enter() {
  // called when state is entered
  // turn on steppers, maybe home steppers, etc.
  digitalWrite(BALL_LIFTER, LOW);
  spinnyStepper.disableStepper();
}

void loop() {
  // called in a loop continuously while in this state
  // monitor sensors, etc.
  /*
  if (digitalRead(SPINNY_LIFTER_PS) == LOW)
  {
    spinnyStepper.setTargetPositionRelativeInRevolutions(100.0);
    while (digitalRead(SPINNY_EXIT_PS) == HIGH) {
      spinnyStepper.processMovement();
    }
    spinnyStepper.setTargetPositionToStop();
    while (!spinnyStepper.processMovement());
  }
  */
}


void exit() {
  // called when state is exited
  // disable steppers, let gate up, etc.
  spinnyStepper.disableStepper();
}

// now you have to implement the various events

void events::startMovement() {
  digitalWrite(BALL_LIFTER, LOW);
  digitalWrite(BALL_LIFTER, HIGH);
  delay(5000);
  digitalWrite(BALL_LIFTER, LOW);
   //if (digitalRead(SPINNY_LIFTER_PS) == LOW) {
  spinnyStepper.enableStepper();
  //spinnyStepper.setStepsPerRevolution(200 * microstepping * transmission);
   spinnyStepper.moveRelativeInRevolutions(-7);
  //spinnyStepper.moveToPositionInRevolutions(-7);
  spinnyStepper.disableStepper();  
  //}
}

}
```


Code We May Need
```c++  
  if(digitalRead(RESET_PIN)==0)
  {redStepper.enableStepper();
  redStepper.moveToHomeInRevolutions(-1,1,1,RED_HOMING_SENSOR);
  blueStepper.enableStepper();

    digitalWrite(LEDS_PIN,LOW);
  blueStepper.moveRelativeInRevolutions(-12);
  delay(1500);
  //blueStepper.processMovement();
  
  redStepper.moveRelativeInRevolutions(0.5);
  delay(500);
  redStepper.moveRelativeInRevolutions(-0.5);
  delay(1000);

  blueStepper.moveRelativeInRevolutions(-5);
  delay(1500);

  blueStepper.moveRelativeInRevolutions(16.5);
  delay(2000);
  digitalWrite(LEDS_PIN,HIGH);

  blueStepper.disableStepper();
  redStepper.disableStepper();
  }

  if(angleStepperVal.changed)
  {
    manager.print("angleStepperVal changed to ");
    manager.println(angleStepperVal.value, DEC);

    float angleVal = constrain(((float) angleStepperVal.value) / 1600.0f, 0, 1.0f);
    redStepper.setTargetPositionInRevolutions(angleVal);

    angleStepperVal.changed = false;
  }

  if(distStepperVal.changed)
  {
    manager.print("distStepperVal changed to ");
    manager.println(distStepperVal.value, DEC);

    blueStepper.setTargetPositionInMillimeters(distStepperVal.value);

    distStepperVal.changed = false;
  }
```