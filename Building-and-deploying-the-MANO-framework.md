As of now, the MANO Framework consists of these plugins:
* **Plugin Manager**: every MANO plugin registers to this service, the PM provides a CLI to control and monitor active plugins
* **Service Lifecycle Manager**: main orchestration component, manages the lifecycle of the serivces
* **Function Lifecycle Manager**: manages the lifecycle of the individual vnfs, based on instructions from the SLM
* **Placement Executive Plugin**: manages the communication between placement SSMs and the core of the MANO framework
* **Specific Manager Registry**: manages the lifecycle of the Service and Function Specific Managers
* **Placement Plugin**: provides the in-house placement algorithm for services

The MANO Framework is implemented as a network of micro-services, where each plugin is a separate micro-service, implemented in a docker container. The following commands show how to create the docker container for each plugin: 

* `docker build -t sonatanfv/pluginmanager -f son-mano-pluginmanager/Dockerfile .`
* `docker build -t sonatanfv/servicelifecyclemanagement -f plugins/son-mano-service-lifecycle-management/Dockerfile .`
* `docker build -t sonatanfv/functionlifecyclemanagement -f plugins/son-mano-function-lifecycle-management/Dockerfile .`
* `docker build -t sonatanfv/specificmanagerregistry -f son-mano-specificmanager/son-mano-specific-manager-registry/Dockerfile .`
* `docker build -t sonatanfv/placementexecutive -f plugins/son-mano-placement-executive/Dockerfile .`
* `docker build -t sonatanfv/placementplugin -f plugins/son-mano-placement/Dockerfile .`
