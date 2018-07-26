The MANO Framework is implemented as a network of micro-services, where each plugin is a separate micro-service, implemented in a docker container. The following commands show how to create the docker container for each plugin: 

* `docker build -t sonatanfv/pluginmanager -f son-mano-pluginmanager/Dockerfile .`
* `docker build -t sonatanfv/servicelifecyclemanagement -f plugins/son-mano-service-lifecycle-management/Dockerfile .`
* `docker build -t sonatanfv/functionlifecyclemanagement -f plugins/son-mano-function-lifecycle-management/Dockerfile .`
* `docker build -t sonatanfv/specificmanagerregistry -f son-mano-specificmanager/son-mano-specific-manager-registry/Dockerfile .`
* `docker build -t sonatanfv/placementexecutive -f plugins/son-mano-placement-executive/Dockerfile .`
* `docker build -t sonatanfv/placementplugin -f plugins/son-mano-placement/Dockerfile .`

To deploy the MANO Framework, one must first create a docker network and a message broker which allow the plugins to communicate with each other. A MongoDB container is also required. To run the entire MANO Framework, run the following commands:

1. `docker network create sonata`
2. `docker run -d -p 5672:5672 --name broker --net=sonata rabbitmq:3.6-management`
3. `docker run -d -p 27017:27017 --name mongo --net=sonata mongo`
4. `HOSTIP=<hosting_ip>`
5. `docker run -d --name pluginmanager --net=sonata --network-alias=pluginmanager -p 8001:8001 -e mongo_host=$HOSTIP sonatanfv/pluginmanager`
6. `docker run -d --name servicelifecyclemanagement --net=sonata --network-alias=servicelifecyclemanagement sonatanfv/servicelifecyclemanagement`
7. `docker run -d --name functionlifecyclemanagement --net=sonata --network-alias=functionlifecyclemanagement sonatanfv/functionlifecyclemanagement`
8. `docker run -d --name placementplugin --net=sonata --network-alias=placementplugin sonatanfv/placementplugin`
9. `docker run -d --name placementexecutive --net=sonata --network-alias=placementexecutive sonatanfv/placementexecutive`
10. `docker run -d --name specificmanagerregistry --net=sonata --network-alias=specificmanagerregistry -v '/var/run/docker.sock:/var/run/docker.sock' sonatanfv/specificmanagerregistry`

Please check specific dockerfiles of each micro-service whether the default ENV variables are correct for your setup.