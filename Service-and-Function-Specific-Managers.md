The 5GTANGO MANO Framework is customizable on a per service/VNF basis. This means that the MANO internal workflows, associated to the supported requests (instantiate, scale, migrate and terminate) can be changed for a single service or VNF. This is done through specific managers. A specific manager is associated to a single network service (service specific manager (SSM)) or VNF (function specific manager (FSM)), and contains instructions which customize the MANO Framework behavior when dealing with this network service or VNF. These instructions are defined as code, and need to be formatted in accordance with the MANO Framework API. A specific manager needs to consume the MANO Framework RabbitMQ message bus, as it is used for all MANO communications. Furthermore, since all MANO Framework components are Docker containers, a specific manager also needs to be packaged as a Docker container. To assist developers in creating and testing specific managers, [tng-sdk-sm](https://github.com/sonata-nfv/tng-sdk-sm) can be used.

There are currently three supported SSM actions (placement, configure and state), and four supported FSM actions (start, stop, configure and state). To inform the MANO Framework that you have a specific manager for any of these actions, the specific manager should be referenced in either the NSD (for SSMs) or VNFD (for FSMs), together with the action, as follows

```
service_specific_managers:
  - id: foobar_ssm
    description: "An foobar SSM."
    image: <path to docker image>
    options:
      - key: "type"
        value: "configure"
      - key: "type"
        value: "state"
```

```
function_specific_managers:
  - id: foobar_fsm
    description: "An foobar FSM."
    image: <path to docker image>
    options:
      - key: "type"
        value: "start"
      - key: "type"
        value: "configure"
```

Once the MANO instantiates a service or a VNF with a descriptor extended like this, it will download the specific manager image and start it. Once again, it is advised to follow the steps in [tng-sdk-sm](https://github.com/sonata-nfv/tng-sdk-sm) to create specific managers, as they auto-connect to the MANO when started. More information regarding the onboarding and registration process can be found [here](Specific-Management-Registry). At the appropriate moment during workflow execution, the MANO will contact the running specific manager with the request to execute the event it is customizing.

Further down, you can find API descriptions for the request and expected response for each of the supported specific manager events.

# Specific management API

All requests and responses are made by posting messages on the RabbitMQ broker. The topic for all messages related to an SSM is `generic.ssm.<ssm_uuid>`, and `generic.fsm.<fsm_uuid>` for an FSM. Each FSM/SSM communicates with the MANO through a virtual host, to ensure isolation.

All messages need a header with the following properties:

* `app_id`: to indicate the sender of the message
* `correlation_id`: an id to identify the message

All payloads are and should be yaml formatted. Each request payload contains either a `ssm_type` or `fsm_type` key. The associated value indicates which event is being requested with this request.

## SSM events

### placement

The SSM placement event performs the mapping of the VNFs and virtual links on the available resources, instead of the MANO Framework. This can be used in cases where a service requires a specific placement algorithm to ensure a good QoS, which can't be obtained by the generic placement algorithm used in the MANO Framework.

#### request

An example of a request can be found [here](https://github.com/sonata-nfv/tng-sdk-sm/blob/master/src/tngsdksm/examples/payloads/ssm/placement_event.yml)

#### response

The response should look like

```
error: null | <error message>
mapping:
  du:
    <vdu1 uuid>: <vim_uuid>
    <vdu2 uuid>: <vim_uuid>
    <vdu3 uuid>: <vim_uuid>
  vl:
    <vl id>:
      vim_id:
      - <vim uuid>
    <vl id>:
      vim_id:
      - <vim uuid>
```

### configure

The SSM configure event prepares for FSM configuration events. It indicates for which VNF an FSM configuration event should be triggered, and what the payload it receives should look like.

#### request

An example of a request can be found [here](https://github.com/sonata-nfv/tng-sdk-sm/blob/master/src/tngsdksm/examples/payloads/ssm/configure_event.yml)

#### response

The response should look like

### state

#### request

An example of a request can be found [here](https://github.com/sonata-nfv/tng-sdk-sm/blob/master/src/tngsdksm/examples/payloads/ssm/placement_event.yml)

#### response

The response should look like
# FSM events

## start

## stop

## configure

## state
**Service** and **Function Specific Managers** are containers, created by a service or function developer, that provide an implementation that customizes the lifecycle of that service or function while being used in the SONATA SP. For the moment, in SONATA, SSMs and FSMs should be implemented in a docker container. The API through which they can communicate with the MANO Framework is described below. SSMs can only communicate with the SLM, FSMs can communicate with both the FLM and the VNF they are attached to.

When a service or a function with associated SSMs or FSMs is being deployed, the Specific Manager Registry on-boards and instantiate these specific managers. More on this process can be found [here](Specific-Management-Registry).

A service or function developer should declare the SSMs and FSMs in the descriptor of the service or VNF. In the service descriptor, a key `service_specific_managers` is required, for the VNF descriptors 'funcion_speficic_managers`. An example of SSM declaration is shown below.


The above snippet should be added to the service descriptor. The example for FSM declaration is similar. The snippet shows the declaration of one SSM. More SSMs can be added to the list. `id`, `description`, `image` and `options` are mandatory fields. `image` should link to where the container image of the SSM is stored (in this case dockerhub). The type of SSM should be declared in the `options` value. An SSM can be of multiple types.

# Classification

The section below will provide more information for the different type of SSMs and FSMs, together with their APIs. All SSMs and FSMs of the same service or function are communicating using the same topig: `generic.ssm.<service_instance_id>` and `generic.fsm.<function_instance_id>`. All headers of requests and responses should contain an `app_id` and a `correlation_id`. All payloads are yaml files. Every outgoing message from the SLM and FLM towards and SSM or FSM will have a key `ssm_type` or `fsm_type`, which the SSMs and FSMs should filter to determine whether the message was intended for them. Possible values for these keys are `start`, `stop`, `configure`, `scale`, `task`, `monitor`. A request to a placement SSM does not need such a field, as it uses another mechanism.

### Placement SSM

The placement SSM is used by the SLM to calculate the placement of the service. The placement plugin receives requests with the following keys:

*`nsd` : the network service descriptor  
*`functions`: a list with the VNF descriptors  
*`topology`: a dictionary with the topology of the infrastructure, as received from the Infrastructure Adaptor  
*`serv_id`: the service instance id of the service that is being placed  
*`nap`: a dictionary with information on the ip and the location of the sources and destinations of the service  

The SSM responds with a message with the following keys:

*`mapping`: either `None`, when a mapping was not possible, or a dictionary. This dictionary has an element for each VNF in the serivce. the `id` of the VNF instance is the key, the value is again a dictionary. This dictionary has `vim` as key, which has the id of that VIM as value.

### Monitoring SSM

The Monitoring SSM will receive all the monitoring data, and can use this to instruct the SLM to start a new workflow to change the configuration of the service that is being monitored. To be able to do this, the Monitoring SSM needs additional data of the service. Therefor, when the service is being deployed, the SLM will inform the Monitoring SSM of this information. The request will contain the following data:

*`nsd`: the descriptor of the service
*`nsr`: the record of the service instance
*`vnfds`: a list of dictionaries, one dictionary per VNF. Each of these dictionaries will have three keys: `id`, `vnfd`, `vnfr`, to indicate the instance id of the VNF, the descriptor and the record of the VNF.

The SLM forwards every message it receives from the Monitoring Manager related to this service to this Monitoring SSM. When the Monitoring SSM decides that a lifecycle event should take place in reaction to the monitoring data, it sends a message on the `monitor.ssm.<service_instance_uuid>` topic. The Monitoring SSM has two options, instruct the SLM to start a new, existing workflow (currently only the service termination workflow is available) or instruct the SLM to run a custom workflow, created by the Monitoring SSM based on the functionalities available in the SLM. The request looks like:

The payload of the message is a yaml encoded dictionary that should include the following fields:

* `workflow` : This field is only present of the SSM wants the SLM to execute an existing workflow. The only option here at this time is 'termination'.
* `schedule`: This list is only present of the SSM wants the SLM to execute a custom workflow. The ordered list contains the tasks that the SLM should execute.
* `service`: custom payload for the service. The value is a dictionary that should contain the field `configure`. The value for this field is the payload that will be forwarded to a configure SSM.
* `vnf`: custom payload for the VNFs. The value is a list of dictionaries, one for each VNF. This dictionary has the key `id` to indicate the instance id of the VNF. Other possible keys are `start`, `stop`, `configure` and `scale`. Each of these keys has a dictionary as value. This dictionary has two keys: `trigger` and `payload`. `trigger` should be `True`, `payload` contains the payload that is forwarded to the start, stop, configure or scale FSM of the VNF.

The `schedule` key contains a list of tasks that the SLM should execute. This list should be based on the tasks available on the [SLM](Service-Lifecycle-Management) page.

### Task SSMs and FSMs

With a task SSM or FSM, the developer can change the schedule of tasks of existing workflows in the SLM or FLM. For example, it can instruct the SLM to start the VNFs after the chaining of the VNFs is done, instead the default position, before the chaining. The task SSM or FSM are called at the start of a workflow. The payload looks as follows:

*`schedule`: contains the old schedule of tasks that are being performed in the current workflow.

The response of the SSM or FSM has the following payload

*`schedule`: contains the new schedule of tasks that should be performed in the current workflow.

### Start FSM

A start FSM is called by the FLM when a VNF should be started. This start FSM is responsible to connect to the actual VM that implements the VNF and execute all the actions, e.g. run a command, to start the VNF.

The payload of the request:

*`content`: the payload for the FSM. Default, this is the function record of the VNF, and content is a dictionary with one key, `vnfr`. This content can be customized though, by a configuration SSM.

The start FSM should use the payload to connect to the VNF and instruct it to start.

Payload of the response:

*`status`: 'COMPLETED' of the lifecycle event was successful
*`error`: `None` if no error occurred, a string if an error occurred.

### Stop FSM

A stop FSM is called by the FLM when a VNF should be stopped. This stop FSM is responsible to connect to the actual VM that implements the VNF and execute all the actions, e.g. run a command, to stop the VNF.

The payload of the request:

*`content`: the payload for the FSM. Default, this is the function record of the VNF, and content is a dictionary with one key, `vnfr`. This content can be customized though, by a configuration SSM.

The stop FSM should use the payload to connect to the VNF and instruct it to stop.

Payload of the response:

*`status`: 'COMPLETED' of the lifecycle event was successful
*`error`: `None` if no error occurred, a string if an error occurred.

### Configure FSM

A configure FSM is called by the FLM when a VNF should be configured. This configure FSM is responsible to connect to the actual VM that implements the VNF and execute all the actions, e.g. run a command, to configure the VNF.

The payload of the request:

*`content`: the payload for the FSM. Default, this is the function record of the VNFs and the record of the service, and content is a dictionary with two keys, `vnfrs` and `nsr`. This content can be customized though, by a configuration SSM.

The configure FSM should use the payload to connect to the VNF and instruct it to configure.

Payload of the response:

*`status`: 'COMPLETED' of the lifecycle event was successful
*`error`: `None` if no error occurred, a string if an error occurred.

### Scale FSM

A scale FSM is called by the FLM when a VNF should be started. This scale FSM is responsible to calculate how the VNF can be scaled, by adding or reducing the number of virtual deployment unit instances.

The payload of the request:

*`content`: the payload for the FSM. This payload is defined by the Monitoring SSM, as this is to only instance that can trigger a scaling event for the VNFs.

Payload of the response:

*`status`: 'COMPLETED' of the lifecycle event was successful
*`error`: `None` if no error occurred, a string if an error occurred.
*`content`: The content that the FLM should forward to the Infrastructure Adaptor, so it knows how to scale the VNF.

