#Students Logs

##10/5/16
I left for San Francisco.

##10/6/16
I went to AutoDesk and they gave us the tour. Then we had a
Workshop of their software, we were taught how to do a chair
Then we went to the Exploratorium. This was probably my 
favorite place to visit because I was able to interact with concepts 
I found interesting. Then after the Exploratorium, our group went 
to the Golden Gate Bridge. 

##10/7/16
We visited the Walt Disney Family Museum, which I loved, 
Because I was able to see the progress Walt’s success. 
After visiting the Walt Disney Family Museum, we traveled to 
AstroStudios, where they showed us their product designs for 
Companies.Then we went to SAP International, which is a 
software manufacturer, the environment was very open and 
carefree yet they still were professional and efficient. 
We ended the day by going to the Computer History Museum, I loved
This place because I was able to explore more about the development 
Of computers.

##10/8/16
We started the day by going to Modern Art Museum, each floor had 
a different concept. I enjoyed reading the description of the art work 
and seeing their inspiration. After we went to Musee Mechanique,
which is just an arcade. After playing for a bit, my friends and
I watched the Blue Angels.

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