#Student Logs

##10/24/16
My group and I got the spinny lifter working, we got it 
to spin a certain amount of revolutions but we couldn't completely
finish because we need more sensors. We wanted to include
the piston with the spinny lifter however, the air flow wasn't
connected properly, the wiring was backwards, and the piston
was too tight, which made it shoot up really fast. My group and 
I split up to get more work done, so Dalton and I are working on the 
coding and hardware and Ixchel and Juliet are working on the 
UI.

##10/25/16
Today, Dalton and I tried to add the sensors in the code, but the 
home sensor at the bottom of the spinny lifter wasn't working properly.
This led us to believe that the sensor was broken, Mr.Stewart told us
that maybe it was not getting any current; However, when we connected 
a different sensor it was getting current through it. 

##10/27/16
Dalton and I learned how to use the testing board to find any faulty 
hardware because we needed to test the sensor at the bottom of spinny lifter.
After using the board, we finally realized that the sensor does work, however
it is positioned in a position where the ball can not be sensed. We will be 
meeting with hardware to find out the best possible way to fix the issue. 
Dalton and I continued to test the sensors but for the cars, and I set up 
all the sensors in the code. After I tried making sense of the testing code 
there was for the cars, but it was code that I have never seen in my life so 
it was a bit difficult. 

##10/28/16
I tried setting up the cpp file for swing arms, but it gave me an error later
in the day so I decided to delete the file. It ended up not being the problem,
but it was not a big deal because the progress on that file was so little. Mr.Stewart
explained to me the LCD screen and Adafruit information, I was looking at Console
11 code to see how the electromagnets were used in the code. Finally the end of the day
was spent trying to make the slider HW code for the rings state(blue stepper), after 
setting up that code, the UI seemed to not match the HW, but with further investigation 
there was no states file in the UI. 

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