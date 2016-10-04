```javascript
void events::motionMachineDemo() {
  if (digitalRead (homeSensor) == HIGH) {
    events::moveSteps();
	delay (5000);
	events::stepsOff();
    events::openGate();
    delay (2500);
    events::closeGate();
  }
// If sensor does not detect the ball, this code will run until the sensor detects the ball
  if (digitalRead (homeSensor) == LOW)
  {
    events::moveRailDown();
    events:: moveRailUp();
    events::moveSteps();
    events::moveRailDown();
    events::openGate();
    delay (2500);
    events::closeGate();
	events::stepsOff();
  }
  
tablet::events::finishDemo();
  
  }


}
```