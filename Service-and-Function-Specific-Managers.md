Service and Function Specific Managers are processes, created by a service or function developer, that customize the lifecycle of that service or function while being used in the SONATA SP. In SONATA, SSMs and FSMs should be implemented in a docker container. The API through which they can communicate with the MANO Framework is described below.

When a service or a function with an associated SSMs or FSMs is being deployed, the Specific Manager Registry will on-board and instantiate these specific managers. More on this process can be found [here](Specific-Management-Registry).

A service or function developer should declare the SSMs and FSMs in the descriptor of the service or VNF. In the service descriptor, a key `service_specific_managers` is required, for the VNF descriptors 'funcion_speficic_managers`.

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


## Classification

### Monitoring SSM

### Task SSMs and FSMs

### Placement SSM

### Start FSM

### Configuration SSM