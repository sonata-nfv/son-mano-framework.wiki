Service and Function Specific Managers are processes, created by a service or function developer, that customize the lifecycle of that service or function while being used in the SONATA SP. In SONATA, SSMs and FSMs should be implemented in a docker container. The API through which they can communicate with the MANO Framework is described below. SSMs can only communicate with the SLM, FSMs can communicate with both the FLM and the VNF they are attached to.

When a service or a function with an associated SSMs or FSMs is being deployed, the Specific Manager Registry will on-board and instantiate these specific managers. More on this process can be found [here](Specific-Management-Registry).

A service or function developer should declare the SSMs and FSMs in the descriptor of the service or VNF. In the service descriptor, a key `service_specific_managers` is required, for the VNF descriptors 'funcion_speficic_managers`. An example of SSM declaration is shown below.

```
service_specific_managers:
  - id: "sonssmservice1task1"
    description: "An task SSM."
    image: "tsoenen/taskssm_fw"
    options:
      - key: "type"
        value: "task"
      - key: "type"
        value: "configure"
      - key: "type"
        value: "monitor"
```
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

The Monitoring SSM will receive all the monitoring data, and can use this to instruct the SLM to start a new workflow to change the configuration of the service that is being monitored. To be able to do this, the Monitorin SSM needs additional data of the service. Therefor, when the service is being deployed, the SLM will inform the Monitoring SSM of this information. The request will contain the following data:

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

With a task SSM or FSM, the developer can change the schedule of tasks of existing workflows in the SLM or FLM. For example, it can instruct the SLM to start the VNFs after the chaining of the VNFs is done, instead the default position, before the chaining.

### Start FSM

### Stop FSM

### Configure FSM

### Scale FSM


