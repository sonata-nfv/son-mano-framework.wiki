*@tsonen: this was already on the Usage page... is this repetition intentional? Is it worthy to do it?*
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

To deploy the MANO Framework, one must first create a docker network and a message broker which allow the plugins to communicate with each other. A MongoDB container is also required. To run the entire MANO Framework, run the following commands:

* `docker network create sonata`
* `docker run -d -p 5672:5672 --name broker --net=sonata rabbitmq:3-management`
* `docker run -d -p 27017:27017 --name mongo --net=sonata mongo`
* `HOSTIP=<hosting_ip>`
* `docker run -d --name pluginmanager --net=sonata --network-alias=pluginmanager -p 8001:8001 -e mongo_host=$HOSTIP -e broker_host=amqp://guest:guest@broker:5672/%2F sonatanfv/pluginmanager`
* `docker run -d --name servicelifecyclemanagement --net=sonata --network-alias=servicelifecyclemanagement -e url_nsr_repository=http://$HOSTIP:4002/records/nsr/ -e url_vnfr_repository=http://$HOSTIP:4002/records/vnfr/ -e url_monitoring_server=http://$HOSTIP:8000/api/v1/ -e url_gk_api=http://$HOSTIP:5000/api/v2/ -e broker_host=amqp://guest:guest@broker:5672/%2F sonatanfv/servicelifecyclemanagement`
* `docker run -d --name functionlifecyclemanagement --net=sonata --network-alias=functionlifecyclemanagement -e url_vnfr_repository=http://$HOSTIP:4002/records/vnfr/ -e url_monitoring_server=http://$HOSTIP:8000/api/v1/ -e url_gk_api=http://$HOSTIP:5000/api/v2/ -e broker_host=amqp://guest:guest@broker:5672/%2F sonatanfv/functionlifecyclemanagement`
* `docker run -d --name placementplugin --net=sonata --network-alias=placementplugin -e broker_host=amqp://guest:guest@broker:5672/%2F sonatanfv/placementplugin`
* `docker run -d --name placementexecutive --net=sonata --network-alias=placementexecutive -e broker_host=amqp://guest:guest@broker:5672/%2F sonatanfv/placementexecutive`
* `docker run -d --name specificmanagerregistry --net=sonata --network-alias=specificmanagerregistry -e network_id=sonata -e broker_host=amqp://guest:guest@broker:5672/%2F -e broker_man_host=http://broker:15672 -e sm_broker_host=amqp://specific-management:sonata@broker:5672 -v '/var/run/docker.sock:/var/run/docker.sock' sonatanfv/specificmanagerregistry`

*@tsonen: most (if not all) this information is repeated from the `README.md`; shouldn't it be simply referenced from there, instead?*

Detailed information on the used ENV parameters can be found on the specific page of each plugin.