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

TESTAR SUT specific protocols allow users to define how the tool connects and interacts with the SUT. 
These protocols are a set of directories inside ``testar\bin\settings`` that contain a java protocol and test.setting file, 
on which it is possible to add new directories (with java + test.setting) to create additional protocols.

By default there are 7 protocols with 7 different implementations, 
which can be modified or used to create additional protocols:
- ``labrecruits_commands_agent_listener``
TESTAR is listening the Goal agents primitive commands to infer a StateModel
- ``labrecruits_commands_testar_agent_dummy_explorer``
TESTAR is an agent that randomly explores (without a navigational map) the environment using primitive commands.
- ``labrecruits_commands_testar_agent_navmesh_explorer``
TESTAR is an agent that randomly explores the environment using primitive commands and the intenral navigational map.
- ``labrecruits_emotional_agent``
Demo protocol to integrate the emotional agent properties inside the TESTAR State Model
- ``labrecruits_goal_agent_listener_complete``
TESTAR is listening the complete Goal agents tactics to infer a StateModel
- ``labrecruits_goal_agent_listener_tick``
TESTAR is listening the deliberation ticks Goal agents tactics to infer a StateModel
- ``labrecruits_goal_testar_agent``
TESTAR is an agent that randomly explores the environment using the LabRecruits Goals.

<img width="729" alt="iv4xr_testar_protocols" src="https://user-images.githubusercontent.com/32359126/145004026-f614e1e2-0cfa-43d6-bd00-0792007825ca.png">

With TESTAR GUI (SUTConnectorValue test.setting) we need to indicate to the tool:
1. Where the LabRecruits executable is located
2. Where the LabRecruits levels are located
3. Which level we want to test

![image](https://user-images.githubusercontent.com/32359126/145004499-5e5e3c9f-78e7-4bbe-ab20-dd2c5256a71e.png)

Inside TESTAR Java Protocol (Edit protocol) we can modify the behaviour of the tool,
and the LabRecruits agent goals (Example: labrecruits_goal_agent_listener_complete):
- Imagine we changed the LabRecruits level we want to test
- Click Edit protocol
- Go to beginSequence method
- Change the goal testing-task
- Compile and close

### TESTAR execution modes
- Spy mode to move the camera on top of LabRecruits and inspect the observed entities that TESTAR observes
- Generate mode to launch and test LabRecruits (also infer a State Model if option enabled)
- View mode to select and open a HTML report for visualization
- Record and Replay modes are not yet functional with LabRecruits

![image](https://user-images.githubusercontent.com/32359126/145001059-ba762bba-1fe1-422d-be6e-27c27ec98ba6.png)

### Videos

