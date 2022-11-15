On this wiki page we are going to offer information about the configuration and execution of TESTAR for the exploration of the LabRecruits system under test.
For any suggestions or error found, please open an issue or send an email to _tanja@testar.org_ and _fernando@testar.org_ .

### Requirements 
- Windows 10 OS
- Java 11
- OrientDB v 3.0.34 (to infer a State Model if option enabled)

### Working on...
- Windows Server 2016, 2019
- Windows 11
- Linux, MacOS and Docker version for LabRecruits running in server mode (without GUI)

### LabRecruits SUT

- ``testar\bin\suts\gym\Windows\bin`` contains LabRecruits demo game
- ``testar\bin\suts\levels`` contains LabRecruits demo levels

Original game repository: https://github.com/iv4xr-project/labrecruits

### LabRecruits Protocols

TESTAR SUT specific protocols allow users to define how the tool connects and interacts with the SUT. 
These protocols are a set of directories inside ``testar\bin\settings``. Every folder protocol contains:
- A Java protocol that contains different java methods to customize the decision making of TESTAR.
- A test.setting file to indicate TESTAR where is the SUT, where is OrientDB, how many actions to execute, etc...

It is possible to create new protocols by creating a new folder with a new java protocol and test.setting file

By default there are 7 protocols with 7 different implementations, 
which can be modified or used to create additional protocols:

- ``labrecruits_commands_agent_listener``\
TESTAR is listening the Goal agents primitive commands to infer a StateModel

- ``labrecruits_commands_testar_agent_dummy_explorer``\
TESTAR is an agent that randomly explores (without a navigational map) the environment using primitive commands.

- ``labrecruits_commands_testar_agent_navmesh_explorer``\
TESTAR is an agent that randomly explores the environment using primitive commands and the intenral navigational map.

- ``labrecruits_emotional_agent``\
Demo protocol to integrate the emotional agent properties inside the TESTAR State Model

- ``labrecruits_goal_agent_listener_complete``\
TESTAR is listening the complete Goal agents tactics to infer a StateModel

- ``labrecruits_goal_agent_listener_tick``\
TESTAR is listening the deliberation ticks Goal agents tactics to infer a StateModel

- ``labrecruits_goal_testar_agent``\
TESTAR is an agent that randomly explores the environment using the LabRecruits Goals.

<img width="729" alt="iv4xr_testar_protocols" src="https://user-images.githubusercontent.com/32359126/145004026-f614e1e2-0cfa-43d6-bd00-0792007825ca.png">

With TESTAR GUI (SUTConnectorValue test.setting) we need to indicate to the tool:
1. Where the LabRecruits executable is located
2. Where the LabRecruits levels are located
3. Which level we want to test

![image](https://user-images.githubusercontent.com/32359126/145004499-5e5e3c9f-78e7-4bbe-ab20-dd2c5256a71e.png)

### iv4XR Tags

Before starting with the java protocols it is important to understand the Taggable functionality of TESTAR objects.

Widget, State, Action and SUT objects represents and contains information of the LabRecruits entities, state, commands/goals to execute and the running game system. These 4 objects are Taggable, which means you can assign Tags to them.

Tags are basically pairs of <Property Name, Property value>. TESTAR contains IV4XRtags to represent the Tags of iv4XR objects.\
``widget.get(IV4XRtags.entityType)`` : Widget object contains an IV4XRtag property with the name ``entityType`` that contains the type of the LabRecruits entity (Button, Door, FireHazard, etc...)

### LabRecruits Java Protocols
Next link contains general information about the Java protocols that TESTAR uses to cutomize the decision making in the different steps of the logical flow execution.\
https://github.com/iv4xr-project/TESTAR_iv4xr/wiki/TESTAR-Java-Protocols

Now we are going to focus on LabRecruits SUT examples
Inside TESTAR Java Protocol (Edit protocol) we can modify the behaviour of the tool.
Let's use ``labrecruits_commands_testar_agent_navmesh_explorer`` as an example:

TODO---------------------

### LabRecruits listener protocols

Goal-Solving agents: https://github.com/iv4xr-project/aplib

TESTAR has been extended with a _listening_ feature that allows to invoke a Goal-Solving iv4XR agent 
and obtain information about what the agent is doing in the state of the SUT.\
TESTAR is not going to execute any action, but will update the test agent every executeAction iteration.

``void beginSequence(SUT system, State state)``\
This method is invoked before TESTAR generates a new sequence.\
User needs to register the state and the system in the GoalLibListener class,
define the desired iv4XR agent goal and also register it in GoalLibListener.
```
GoalLibListener.setState(state);
GoalLibListener.setSUT(system);
goal = SEQ(GoalLibListener.entityInteracted("button1"));
GoalLibListener.setAgentSubGoals(goal.getSubgoals());
```

### TESTAR execution modes
- Spy mode to move the camera on top of LabRecruits and inspect the observed entities that TESTAR observes
- Generate mode to launch and test LabRecruits (also infer a State Model if option enabled)
- View mode to select and open a HTML report for visualization
- Record and Replay modes are not yet functional with LabRecruits

![image](https://user-images.githubusercontent.com/32359126/145001059-ba762bba-1fe1-422d-be6e-27c27ec98ba6.png)

### Videos

