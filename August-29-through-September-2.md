#Motion Machine Code
```c++
//////////////////////////////////////////////////////////
//                   Motion Machine Code                //
//                   by Jennifer Vazquez                //
//                   September 2, 2016                  //
//////////////////////////////////////////////////////////

#include "SpeedyStepper.h"
#include "RCServo.h"
#include "states.h"
namespace MOTIONMACHINE {
SpeedyStepper cartStepper; //Red cart
RCServo gateServo; //Gate
int motorPin 4= ; //Pin at which the steps are connected to board
int gateServoPin = 57; //Pin at which the gate is connected to board
int homeLimitSwitchPin = 56;
int homeSensor = 58;
int maxDistance = 305;
int speedInMillimeters = 20;
int accelerationInMillimeters = 10;

void setup() {
  // put your setup code here, to run once:
  pinMode (homeSensor, INPUT_PULLUP);
  cartStepper.connectToPort(1);
  cartStepper.enableStepper();
  cartStepper.setStepsPerMillimeter(25); //25 steps per millimeter
  cartStepper.setSpeedInMillimetersPerSecond(speedInMillimeters); //20 millimeters per second
  cartStepper.setAccelerationInMillimetersPerSecondPerSecond(accelerationInMillimeters);
  gateServo.connectToPin(gateServoPin, 600, 2200, -1);
  cartStepper.moveToHomeInMillimeters(-1, speedInMillimeters, maxDistance, homeLimitSwitchPin);



}

void loop() {
  // put your main code here, to run repeatedly:
  
  
}

void events::closeGate() {
  gateServo.setMoveToServoPosition(-1, 40);

}
void events::openGate() {
  gateServo.setMoveToServoPosition(1, 40);

}
void events::moveSteps() {
  pinMode (motorPin, OUTPUT);
  digitalWrite (motorPin, HIGH);
  }
  
void events::stepsOff()  {
  pinMode (motorPin, OUTPUT);
  digitalWrite (motorPin, LOW);	
}

void events::moveRailUp() {
   cartStepper.moveToPositionInMillimeters(229);
}

void events::moveRailDown() {
cartStepper.moveToPositionInMillimeters(0);
}
}
```