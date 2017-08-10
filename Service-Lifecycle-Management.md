The Service Lifecycle Manager (SLM) is the central MANO Framework plugin. It orchestrates the entire lifecycle of every service that is being deployed with the SONATA Service Platform. As of now, a user of the SONATA Service Platform (SP) can take two actions with regards to services: instantiate a new service and terminate a running service. the SONATA Gatekeeper validates these requests and then forwards them to the SLM.

The SLM uses the SONATA message broker to communicate with other MANO plugins and SP compoments. The payloads of all these messages are YAML files.

# User exposed workflows

The following two SLM workflows can be triggered by a SONATA SP user, trough the BSS and the Gatekeeper.

## Instantiate a new service

The Gatekeeper makes a new service instantiation request by sending a message on the SONATA message broker. This message is being sent on the `serivce.instances.create` topic. When the SLM receives a message on this topic, it performs the following tasks.

### Validate the request

The SLM will check whether the format of the request is correct. The request should include the descriptors of the service and the involved VNFs.

### Inform the GK of validation

The SLM will inform the GK whether the validation was successful or not. This is done by sending a message on the `service.instances.create` topic with the same `correlation_id` as the received message. The payload of the message will indicate whether the SLM continues or aborts the instantiation with a 'status' field of 'INSTANTIATING' or 'ERROR'.

### Onboarding Service Specific Managers

### Instantiating Service Specific Managers

### Requesting the topology

The SLM will request the topology of the available infrastructure from the Infrastructure Adaptor (IA), the SP component that manages the VIMs, on the `infrastructure.management.compute.list` topic.

### Requesting the placement

## Terminate a running service

# Custom workflows