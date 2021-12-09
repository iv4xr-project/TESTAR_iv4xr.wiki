On this wiki page we are going to offer information about the configuration and execution of TESTAR for the exploration of the Space Engineers system under test.
For any suggestions or error found, please open an issue or send an email to _tanja@testar.org_ and _fernando@testar.org_ .

### Requirements 
- Windows 10 OS
- Java 11
- OrientDB v 3.0.34 (to infer a State Model if option enabled)

### Working on...
- Windows Server 2016, 2019
- Windows 11

### Space Engineers SUT
Space Engineers (SE) game requires the installation of Windows dynamic-link libraries https://github.com/iv4xr-project/iv4xr-se-plugin
- `C:\Program Files (x86)\Steam\steamapps\common\SpaceEngineers\Bin64\SpaceEngineers.exe` is the default steam directory that contains SE
- `testar\bin\suts\se_levels` contains SE local levels with specific scenarios

TESTAR SUT specific protocols allow users to define how the tool connects and interacts with the SUT. 
These protocols are a set of directories inside ``testar\bin\settings`` that contain a java protocol and test.setting file, 
on which it is possible to add new directories (with java + test.setting) to create additional protocols.

By default there are 4 protocols with 4 different implementations, 
which can be modified or used to create additional protocols:
- ``se_commands_testar_dummy``
TESTAR is a dummy agent that moves back,front,right and left, placing blocks and using tools.
- ``se_commands_testar_movement``
TESTAR is an agent that randomly selects a block entity to move towards them and use grinder or welder tools.
- ``se_commands_testar_navigate``
TESTAR is an agent that randomly selects a block entity and navigates to it by using a 2D pathfinding algorithm.
- ``se_commands_testar_teleport``
TESTAR is an agent that uses admin controls to allow teleportation to entities or coordinates.

![se_testar_gui](https://user-images.githubusercontent.com/32359126/145449090-7ac79417-7844-4462-903b-2e3b1ce922d6.png)

If SUTConnector is COMMAND_LINE, TESTAR will start a new SE game instance with a specific SE local level.
For this we need to indicate to the tool (SUTConnectorValue test.setting) 
1. Where the SE game executable is located
2. Where the SE local level is located

![image](https://user-images.githubusercontent.com/32359126/145449925-c5966b4b-4140-4b98-bbca-79309675a337.png)

If SUTConnector is SUT_PROCESS_NAME, TESTAR will connect to the running SE instance and the running level.
For this we need to indicate to the tool (SUTConnectorValue test.setting) 
1. SE process name (`SpaceEngineers.exe` by default)

![image](https://user-images.githubusercontent.com/32359126/145450053-6ba65ac8-e850-4819-8ba6-9c6d94628f27.png)

Inside TESTAR Java Protocol (Edit protocol) we can modify the behaviour of the tool.
- Imagine we want to add a block entity as an interactive widget
- Click Edit protocol
- Go to movementEntities set list
- Add or remove a block type name
- Compile and close

### TESTAR execution modes
- Spy mode to get a list of the observed entities and use a grid tool to inspect the properties of a specific block.
- Generate mode to launch and test SE (also infer a State Model if option enabled)
- View mode to select and open a HTML report for visualization
- Record and Replay modes are not yet functional with SE

![image](https://user-images.githubusercontent.com/32359126/145001059-ba762bba-1fe1-422d-be6e-27c27ec98ba6.png)

### Videos