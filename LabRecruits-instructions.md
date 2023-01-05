### LabRecruits SUT

- ``testar\bin\suts\gym\Windows\bin`` LabRecruits demo game is downloaded automatically when TESTAR compiles.
- ``testar\bin\suts\levels`` contains LabRecruits demo levels

Original game repository: https://github.com/iv4xr-project/labrecruits

### LabRecruits Protocols

TESTAR SUT-specific protocols allow users to define how the tool connects and interacts with the SUT. 
These protocols are a set of directories inside ``testar\bin\settings``. Every folder protocol contains the following:
- A Java protocol that contains different java methods to customize the decision-making of TESTAR.
- A test.setting file to indicate TESTAR where the SUT is, where OrientDB is, how many actions to execute, etc...

It is possible to create new protocols by creating a new folder with a new java protocol and test.setting file

By default, there are 7 protocols with 7 different implementations, 
which can be modified or used to create additional protocols:

- ``labrecruits_commands_agent_listener``\
TESTAR is listening the Goal agent's primitive commands to infer a StateModel

- ``labrecruits_commands_testar_agent_navmesh_explorer``\
TESTAR is an agent that randomly explores the environment using primitive commands and the internal navigational map.

- ``labrecruits_emotional_agent``\
Demo protocol to integrate the emotional agent properties inside the TESTAR State Model

- ``labrecruits_goal_agent_listener_complete``\
TESTAR is listening the complete Goal agent's tactics to infer a StateModel

- ``labrecruits_goal_agent_listener_tick``\
TESTAR is listening the deliberation ticks Goal agent's tactics to infer a StateModel

- ``labrecruits_goal_testar_agent``\
TESTAR is an agent that randomly explores the environment using the LabRecruits Goals.

- ``labrecruits_testar_reinforcement_learning``\
TESTAR uses the Reinforcement Learning framework to make action selection decisions.

<img width="729" alt="iv4xr_testar_protocols" src="https://user-images.githubusercontent.com/32359126/145004026-f614e1e2-0cfa-43d6-bd00-0792007825ca.png">

With TESTAR GUI (SUTConnectorValue test.setting) we need to indicate to the tool:
1. Where the LabRecruits executable is located
2. Where the LabRecruits levels are located
3. Which level do we want to test

![image](https://user-images.githubusercontent.com/32359126/145004499-5e5e3c9f-78e7-4bbe-ab20-dd2c5256a71e.png)

### iv4XR Tags

Before starting with the java protocols, it is important to understand the Taggable functionality of TESTAR objects.

Widget, State, Action, and SUT objects represent and contain information of the LabRecruits entities, state, commands/goals to execute, and the running game system. These 4 objects are Taggable, which means you can assign Tags to them.

Tags are basically pairs of <Property Name, Property value>. TESTAR contains IV4XRtags to represent the Tags of iv4XR objects.\
``widget.get(IV4XRtags.entityType)`` : Widget object contains an IV4XRtag property with the name ``entityType`` that contains the type of the LabRecruits entity (Button, Door, FireHazard, etc...)

### LabRecruits Java Protocols
Next link contains general information about the Java protocols that TESTAR uses to cutomize the decision making in the different steps of the logical flow execution.\
https://github.com/iv4xr-project/TESTAR_iv4xr/wiki/TESTAR-Java-Protocols

Now we are going to focus on LabRecruits SUT examples
Inside TESTAR Java Protocol (Edit protocol) we can modify the behaviour of the tool.
Let's use ``labrecruits_commands_testar_agent_navmesh_explorer`` as an example:

* ``protected Set<Action> deriveActions(SUT system, State state)``\
Indicate to TESTAR which actions to derive in the observed states.

```
1. Always add the possibility to explore the navigable nodes
labActions = exploreVisibleNodesActions(labActions, state, labRecruitsEnv, agentId);

2. For every observed entity
for(Widget w : state) {
	2.1 Add the possibility of moving toward it
	labActions.add(new labActionCommandMove(w, labRecruitsEnv, agentId, w.get(IV4XRtags.entityPosition), false, false, false));
	2.2 If the entity is interactive, add the possibility to move and interact with it
	if(isInteractiveEntity(w)) {
		labActions.add(new labActionCommandMoveInteract(w, labRecruitsEnv, agentId, w.get(IV4XRtags.entityPosition), false, false, false));
	}
}
```

* ``protected Action selectAction(State state, Set<Action> actions)``\
Indicate to TESTAR how to select an action from all the available ones.

```
1. If the State Model is active, we can use the model information to select the next action to execute
stateModelManager.getAbstractActionToExecute(actions);

2. By default, the RandomActionSelector is the available option
RandomActionSelector.selectAction(actions);
```

* ``protected boolean executeAction(SUT system, State state, Action action)``\
Save the information about the selected action in the HTML report and execute it.

```
htmlReport.addSelectedAction(state, action);
action.run(system, state, settings.get(ConfigTags.ActionDuration, 0.1));
```

### LabRecruits listener protocols

Goal-Solving agents: https://github.com/iv4xr-project/aplib

TESTAR has been extended with a _listening_ feature that allows to invoke a Goal-Solving iv4XR agent 
and obtaining information about what the agent is doing in the state of the SUT.\
TESTAR will not execute any action but will update the test agent every executeAction iteration.

``void beginSequence(SUT system, State state)``\
This method is invoked before TESTAR generates a new sequence.\
The user needs to register the state and the system in the GoalLibListener class,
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
- View mode to select and open an HTML report for visualization
- Record and Replay modes are not yet functional with LabRecruits

![image](https://user-images.githubusercontent.com/32359126/145001059-ba762bba-1fe1-422d-be6e-27c27ec98ba6.png)

### Videos
* https://www.youtube.com/watch?v=st4FL_mMflE
