SONATA's MANO framework is the core of SONATA's service platform and builds a flexible orchestration system. It consists of a set of loosely coupled components (micro services) that use a message broker to communicate. These components are called MANO plugins and can easily be replaced to customize the orchestration functionalities of the platform.

As of now, the MANO Framework consists of these plugins:
* **Plugin Manager**: every MANO plugin registers to this service, the PM provides a CLI to control and monitor active plugins
* **Service Lifecycle Manager**: main orchestration component, manages the lifecycle of the serivces
* **Function Lifecycle Manager**: manages the lifecycle of the individual vnfs, based on instructions from the SLM
* **Placement Executive Plugin**: manages the communication between placement SSMs and the core of the MANO framework
* **Specific Manager Registry**: manages the lifecycle of the Service and Function Specific Managers
* **Placement Plugin**: provides the in-house placement algorithm for services

The **Service Lifecycle Manager (SLM)** is the main component of the MANO Framework. As of now, it implements and exposes two workflows, through the Gatekeeper, to the user: _Instantiate a new service_ and _Terminate a running service_. Next to this, the SLM also implements a mechanism that allow other MANO components to instruct the SLM to start a customised workflow, e.g. to scale or reconfigure the service. While executing these workflows, the SLM will delegate some tasks to the other MANO Plugins: The **Function Lifecycle Manager(FLM)** handles the lifecycle events of single VNFs and the **Specific Manager Registry** handles the lifecycle of Service Specific Managers (SSMs) and Function Specific Managers (FSMs) which are processes provided by the service developer that customise parts of the service and function lifecycles.The **Placement Plugin** is used to calculate the placement of a service.