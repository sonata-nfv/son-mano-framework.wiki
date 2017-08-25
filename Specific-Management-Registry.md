Specific Manager Registry (SMR) is a MANO framework plugin that is responsible for FSM/SSMs lifecycle management including onboarding, instantiating, registering, updating, and terminating. SMR interacts with other MANO framework plugins through the message broker, e.g., to obtain SSM onboarding request from SLM.

## Features:

The Followings are the futures provided by SMR:
 
### SSMs and FSMs Onboarding

SSM/FSM Onboarding function downloads SSM/FSM images from the docker registry that stores the SSM/FSM images. It retrieves SSM and FSM image URIs from Network Service Descriptor (NSD) and Virtual Network Function Descriptor (VNFD), respectively. SMR obtains NSDs from Service Lifecycle Management (SLM) and VNFDs from Function Lifecycle Management (FLM) through onboarding message requests.

### SSMs and FSMs Instantiation and Registration

SMR instantiation function is responsible for starting SSM/FSM containers. SLM triggers this function for SSMs by sending an instantiation request message to SMR which contains the UUID of the service that the SSM belongs to. For FSMs, the triggering message comes from FLM which contains the UUID of the corresponding network function. This function is also responsible for SSM/FSM registration. Once SSM/FSM has been instantiated, it sends a registration request to SMR. Then, SMR generates a UUID for the SSM/FSM and stores a record of it in the SSM/FSM repository.

### SSMs and FSMs Updating

### SSMs and FSMs Termination