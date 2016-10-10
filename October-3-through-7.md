#Demo Loading Scene
In Hardware:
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
```

In COMM File:
```
    def tablet():
        def events():
            finishDemo
            finishAction
```

In Control Panel:
```javascript
  //Motion Machine Demo
  var startSceneButtons = ["Play Game", "Demo"];
  var startSceneButtonActions = [this.startMotionMachineButtonAction.bind(this), this.motionMachineDemo.bind(this)];
  this.MotionMenuScene = new ButtonsScene("PLAY OR DEMO?", "", startSceneButtons, startSceneButtonActions, homeToMenuSceneAction, null, null, {size:50, leading:50});
  stage.addScene("MotionMenuScene", this.MotionMenuScene);
  
  manager.setEventHandler(MOTIONMACHINE.tablet.events.finishDemo, this.finishedAction.bind(this));

ControlPanelMotionMachine.prototype.startMotionMachineButtonAction = function() {
	stage.transitionTo('ControlPanelMotionMachine'); // Switch to next scene --> "ControlPanelMotionMachine"
	manager.changeState(STATE_MOTIONMACHINE); // change state to PerpetualBallMachine
}

ControlPanelMotionMachine.prototype.motionMachineDemo = function() {
	console.log("called Motion Machine startSceneDemo action");
	MOTIONMACHINE.master.events.motionMachineDemo();

	stage.pause("Demoing Motion Machine"); // DEMO
  //run demo then transition to next game
}

//demo is over, hardware sends event to tablet to resume screen, user has choice to try again or move forward
ControlPanelMotionMachine.prototype.finishedAction = function(){
  console.log("called Motion Machine finished Action");
  stage.resume();
  stage.transitionTo('motionMachineSelect');
}
```