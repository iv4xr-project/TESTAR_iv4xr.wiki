The TESTAR-iv4xr software can be built with Gradle.

### Import Gradle project into Eclipse (similar to other IDEs with Gradle)

1. Create a new empty workspace for Eclipse in a folder that is not the folder that contains the source
code.  
2. Select File -> Import to open the import dialog
3. Select Gradle -> Existing Gradle project to open the import dialog 
4. Select the folder that contains the root of the source code and start the import

It should be possible to build the project using the instructions provided in the next section.

### windows.dll (Allows TESTAR execution on Windows)

TESTAR uses the ``windows.dll`` library to make calls to the Windows 10 systems.

By default, there is a ``windows.dll`` inside ``\testar\resources\windows10\`` directory, 
which is copied when we create a default distributed version, avoiding creating a new windows.dll in each compilation.

If we add or modify functionality on the interaction with Windows 10 environments, we will need to compile a new windows.dll instead of copying the current version.

### Gradle tasks

`gradlew` is the instruction to use the Gradle wrapper. 

TESTAR downloads Gradle wrapper dependencies into the system and uses it to compile the project. The Gradle version indicated inside `TESTAR_dev\gradle\wrapper\gradle-wrapper.properties`

`gradle` uses the environment variables to use the Gradle version of the system.

#### gradle build
``gradle build`` task: is configured to compile TESTAR project at Java level for error and warning checking.

#### gradle iv4xrDefaultDistribution
``gradle iv4xrDefaultDistribution`` task: uses the default ``windows.dll`` to prepare the distributed version.

NOTE: Use this task to create a distributed TESTAR version without installing Visual Studio dependencies.

This task will also execute ``downloadAndUnzipLabRecruits`` task: to download the LabRecruits game from [github LabRecruits](https://github.com/iv4xr-project/TESTAR_iv4xr/releases/download/v3.0/labrecruits_2.2.1_windows_30fps.zip).

Distributed files created inside:
- ``testar\target\install\testar\bin``
- ``testar\target\distributions\testar.zip``

#### Running Gradle in Eclipse
TODO use debugging task and execute Main java class