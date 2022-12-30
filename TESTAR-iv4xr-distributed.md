## Distributed TESTAR exploration for LabRecruits game

The distributed approach launches a centralized OrientDB server and multiple TESTAR docker instances in parallel to coordinate the selection and execution of actions. This approach helps to improve the exploration and model inference efficiency.

**branch:** distributed_dev  
https://github.com/iv4xr-project/TESTAR_iv4xr/tree/distributed_dev

### Requirements
* OS: Windows 10, 11, Server 2016, 2019, 2022
* Docker software installed

It is possible to adapt the [run_distributed_labrecruits.bat](https://github.com/iv4xr-project/TESTAR_iv4xr/blob/distributed_dev/run_distributed_labrecruits.bat) batch file to Unix `.sh` and execute it for Unix systems.

### Overview
Batch file that coordinates the built of TESTAR, deployment of the centralized OrientDB server, built of the docker images, and the execution of the dockerized TESTAR instances: [run_distributed_labrecruits.bat](https://github.com/iv4xr-project/TESTAR_iv4xr/blob/distributed_dev/run_distributed_labrecruits.bat)

Dockerfile that creates a docker image with TESTAR, java 16, labrecruits SUT Linux version, and other dependencies: [Dockerfile](https://github.com/iv4xr-project/TESTAR_iv4xr/blob/distributed_dev/Dockerfile)

Shell file that selects the TESTAR protocol and executes the TESTAR agent inside each deployed Docker container: [runLabRecruitsImage](https://github.com/iv4xr-project/TESTAR_iv4xr/blob/distributed_dev/runLabRecruitsImage)

![DistributedExploration](https://user-images.githubusercontent.com/32359126/210085189-affb4870-d94f-410a-96a6-26fda8889680.png)

### ISSUES
* [runLabRecruitsImage](https://github.com/iv4xr-project/TESTAR_iv4xr/blob/distributed_dev/runLabRecruitsImage): Convert the end of the line to UNIX because this file will be executed inside the Ubuntu docker container. This avoids the `\r\n` issue (Windows carriage return).
* [OrientDB object serialization](https://github.com/iv4xr-project/TESTAR_iv4xr/issues/1): Use the offered [OrientDB_iv4xr_version](https://github.com/iv4xr-project/TESTAR_iv4xr/releases/download/v3.3/orientdb-3.0.34_testar_iv4xr.zip) that include iv4xr libraries to avoid the exceptions when saving Vec3 or other iv4xr dependent classes in the State Model. 