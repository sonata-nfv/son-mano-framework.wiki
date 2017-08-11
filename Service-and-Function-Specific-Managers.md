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

The section below will provide more information for the different type of SSMs and FSMs, together with their APIs. All SSMs and FSMs of the same service or function are communicating using the same topig: `generic.ssm.<service_instance_id>` and `generic.fsm.<function_instance_id>`. All headers of requests and responses should contain an `app_id` and a `correlation_id`. All payloads are yaml files.

### Placement SSM

The placement SSM is used by the SLM to calculate the placement of the service. The placement plugin receives requests with the following keys:

`nsd` : the network service descriptor 
`functions`: a list with the VNF descriptors 
`topology`: a dictionary with the topology of the infrastructure, as received from the Infrastructure Adaptor 
`serv_id`: the service instance id of the service that is being placed 
`nap`: a dictionary with information on the ip and the location of the sources and destinations of the service 


### Configuration SSM

### Monitoring SSM

### Task SSMs and FSMs

### Start FSM

### Stop FSM

### Configure FSM

### Scale FSM


