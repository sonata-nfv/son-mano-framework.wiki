SONATA's MANO framework is the core of SONATA's service platform and builds a flexible orchestration system. It consists of a set of loosely coupled components (micro services) that use a message broker to communicate. These components are called MANO plugins and can easily be replaced to customize the orchestration functionalities of the platform.

As of now, the MANO Framework consists of these plugins:
* **Plugin Manager**: every MANO plugin registers to this service, the PM provides a CLI to control and monitor active plugins
* **Service Lifecycle Manager**: main orchestration component, manages the lifecycle of the serivces
* **Function Lifecycle Manager**: manages the lifecycle of the individual vnfs, based on instructions from the SLM
* **Placement Executive Plugin**: manages the communication between placement SSMs and the core of the MANO framework
* **Specific Manager Registry**: manages the lifecycle of the SSMs and FSMs
* **Placement Plugin**: provides the in-house placement algorithm for services