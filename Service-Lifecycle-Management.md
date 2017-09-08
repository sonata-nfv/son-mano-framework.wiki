The **Service Lifecycle Manager** (**SLM**) is the central MANO Framework plugin. It orchestrates the entire lifecycle of every service that is being deployed with the SONATA Service Platform. As of now, a user of the SONATA Service Platform (SP) can take two possible actions regarding services: instantiate a new service and terminate a running service. The SONATA Gatekeeper validates these requests and then forwards them to the SLM.

The SLM uses the SONATA message broker to communicate with other MANO plugins and SP compoments. The payloads of all these messages are YAML files.

The workflows described in [User Exposed workflows](Service-Lifecycle-Management#user-exposed-workflows) can be customised by the developer of the service, as described in [Customised workflows](Service-Lifecycle-Management#custom-workflows). This is done through the use of Service and Function Specific Managers. These Managers can even create completely new workflows that the SLM will execute.

When deploying the SLM, the following ENV parameters can be set:

* `url_nsr_repository`: the link to database where the service records are stored/retrieved from;
* `url_vnfr_repository`: the link to the database where the function records are stored/retrieved from;
* `url_gk_api`: the link to the gatekeeper API, where descriptors can be retrieved from;
* `url_monitoring_server`: the link to the monitoring server, where monitoring instructions are posted;
* `broker_host`: the link to the RabbitMQ message broker.

Default values for these ENV variables are

* `url_nsr_repository`: `http://son-catalogue-repos:4011/records/nsr/`;
* `url_vnfr_repository`: `http://son-catalogue-repos:4011/records/vnfr/`;
* `url_gk_api`: `http://son-gtkapi:5000/api/v2/`;
* `url_monitoring_server`: `http://son-monitor-manager:8000/api/v1/`;
* `broker_host`: `amqp://guest:guest@broker:5672/%2F`;

# User exposed workflows

Two SLM workflows can be triggered by a SONATA SP user, trough the BSS and the Gatekeeper: [Instantiate a service](Service-Lifecycle-Management#instantiate-a-new-service) and [Terminate a service](Service-Lifecycle-Management#terminate-a-running-service)

## Instantiate a service

The Gatekeeper makes a new service instantiation request by sending a message to the SONATA message broker. This message is being sent on the `service.instances.create` topic. When the SLM receives a message on this topic, it performs the following tasks (the API for this interaction can be found [here](Usage#instantiate-a-new-service)).

### Validate the request

The SLM will check whether the format of the request is correct. The request should include the descriptors of the service and the involved VNFs.

### Inform the GK of validation

The SLM will inform the GK whether the validation was successful or not. This is done by sending a message on the `service.instances.create` topic as described [here](Usage#instantiate-a-new-service).

### Onboarding Service Specific Managers

The SLM checks whether any Service Specific Managers (SSMs) are defined in the service descriptor. If so, it requests the Specific Manager Registry (SMR) to onboard these SSMs through [this](Specific-Management-Registry#onboarding-ssms-and-fsms) API.

### Instantiating Service Specific Managers

If SSMs where on-boarded, they need to be instantiated through [this](Specific-Management-Registry#onboarding-ssms-and-fsms) API. From this point onwards, the SSMs are operational. The SLM classifies the available SSMs as described [here](Service-and-Function-Specific-Managers#classification).

### Contact a Task SSM

If the SSM classification shows that a task SSM was provided, the SLM will request it to update the task list of this running workflow. This means that the task SSM can indicate that any of the following steps should be skipped, executed in a different order or enlarged by additional tasks. These processes and APIs are described in (Service-and-Function-Specific-Managers#task-ssms-and-fsms).

### Requesting the topology

The SLM will request the topology of the available infrastructure from the Infrastructure Adaptor (IA), the SP component that manages the VIMs, on the `infrastructure.management.compute.list` topic. The API for this call is described [here](Usage#to-request-topology-information).

### Requesting the placement

If no placement SSM is provided by the service, the SLM will contact the MANO placement plugin to calculated the placement. This is done with [this](Placement-Plugin#api) API. If a Placement SSM is provided, the SLM will contact that SSM instead of the in-house plugin to calculate the placement. The API for this is described [here](Service-and-Function-Specific-Managers#placement-ssm).

### Prepare the infrastructure

The SLM contacts the IA to indicate that a new service instantiation is started: [API](Usage#to-announce-a-new-service). This call indicates which VIMs will be used by the service, and which VNF is going on which VIM.

### Deploy the VNFs

For each VNF in the service, the SLM instructs the Function Lifecycle Manager(FLM) to deploy the VNF: [API](Function-Lifecycle-Management#deploy-a-vnf).

### Start the VNFs

For each VNF in the service, the SLM instructs the FLM to start the VNF: [API]((Function-Lifecycle-Management#start-a-vnf). During the VNF start event, an FSM will connect to the VNF and perform any configuration required to start the VNF.

### Chain the VNFs

The SLM instructs the Infrastructure Adaptor to chain the VNFs in the service: [API](Usage#to-chain-vnfs).  

### Store the service record

Based on the so far collected data, the SLM generates a record for the service and stores it in the repositories: [API](Usage#service-and-function-record-rest-api).

### Configure the WAN

The SLM instructs the Infrastructure Adaptor to configure the WAN, so that traffic will start flowing through the VNFs: [API](Usage#to-configure-the-wan).

### Start Monitoring
If VNFs need to be monitored, which is described in their descirptors, the SLM will instruct the Monitoring Manager to start monitoring them: [API](Usage#monitoring-rest-api). If a Monitoring SSM is provided, the SLM will forward any monitoring messages it receives from the Monitoring Manager to this SSM, and listen for instructions that this SSM is giving the SLM to react to the monitoring data. More in this can be found [here](Service-and-Function-Specific-Managers#monitoringssm).

### Inform the Gatekeeper of the instantiation status

When the instantiation workflow is finished, the SLM will indicate the Gatekeeper what the result of the workflow is, using tis [API](Usage#instantiate-a-new-service).

## Terminate a running service

The Gatekeeper makes request to terminate a running service by sending a message on the SONATA message broker. This message is being sent on the `service.instance.terminate` topic. When the SLM receives a message on this topic, it performs the following tasks (the API for this interaction can be found [here](Usage#terminate-a-running-service)).

### Inform the Gatekeeper that the request is received

The SLM first indicates to the Gatekeeper that the request was received: [API](Usage#terminate-a-running-service).

### Stop Monitoring

The SLM informs the Monitoring Manager that it is no longer needed to monitor any of the VNFs that are part of the service that is being terminated, with [this](Usage#monitoring-rest-api) API.

### Deconfigure the WAN

The SLM will instruct the Infrastructure Adaptor to deconfigure the WAN, so that traffic stops flowing through the VNFs, with [this](Usage#to-deconfigure-the-wan) API.

### Unchain the VNFs

The SLM will instruct the Infrastructure Adaptor to unchain the VNFs with [this](Usage#to-unchain-vnfs)  API.

### Stop the VNFs

For each VNF in the service, the SLM instructs the FLM to stop the VNF: [API]((Function-Lifecycle-Management#stop-a-vnf). During the VNF stop event, an FSM will connect to the VNF and perform any configuration required to stop the VNF.

### Terminate the service

The SLM will instruct the Infrastructure Adaptor to remove any artifacts of the service with [this](Usage#to-remove-a-service) API.

### Terminate the SSMs and FSMs

The SLM instructs the Specific Manager Registry to terminate any running SSM or FSM related to this service or its VNFs with [this](Specific-Management-Registry#terminatingssmsandfsms) API.

### Update the records

The SLM will contact the repositories with an update for the service and function records, to reflect the newly terminated state, using [this](Usage#service-and-function-record-rest-api) API.

### Inform the Gatekeeper

The SLM will report to the Gatekeeper on the final state of the termination workflow, using [this](Usage#terminate-a-running-service) API.

# Custom workflows

The developer of a service can customize its lifecycle through SSMs. By adding a [task SSM](Service-and-Function-Specific-Managers), the tasks that are being executed by the SLM to satisfy a workflow can be adapted. Tasks can be removed, changed or added, as described [here](Service-Lifecycle-Management#contact-a-task-ssm). 

Tasks that a task SSM can add are:

* `Configure VNFs`: This task will instruct the Function Lifecycle Manager to trigger a configure FSM for each VNF, if one is available. This task is used to send additional data to the VNFs that is not provided in the `Start VNFs` task. The API for this call to the FLM is described [here](Function-Lifecycle-Management#configure-a-vnf).
* `Consult with a configure SSM`: This task will consult with a configure SSM that can customize the payload that other tasks receive. For example, if a service developer is not satisfied with the payload that a start FSM is receiving, it can customize this payload trough the use of a configure SSM. The API for this is described [here](Service-and-Function-Specific-Managers#ConfigurationSSM)

Next to adapting the tasks in an existing workflow, a developer can also instruct the SLM to execute a custom workflow, created by the developer, when a monitoring event occurs. Such an instruction can only be given by a Monitoring SSM. The SLM is listening on the topic `monitor.ssm.<service_instance_uuid>` for such instructions. Such a  message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message

The payload of the message is a yaml encoded dictionary that should include the following fields:

* `workflow` : This field is only present of the developer wants the SLM to execute an existing workflow. The only option here at this time is 'termination'.
* `schedule`: This list is only present of the developer wants the SLM to execute a custom workflow. The ordered list contains the tasks that the SLM should execute.
* `service`: custom payload for the service. The value is a dictionary that should contain the field `configure`. The value for this field is the payload that will be forwarded to a configure SSM.
* `vnf`: custom payload for the VNFs. The value is a list of dictionaries, one for each VNF. This dictionary has the key `id` to indicate the instance id of the VNF. Other possible keys are `start`, `stop`, `configure` and `scale`. Each of these keys has a dictionary as value. This dictionary has two keys: `trigger` and `payload`. `trigger` should be `True`, `payload` contains the payload that is forwarded to the start, stop, configure or scale FSM of the VNF.

Examples of tasks that can fit in the `schedule` for the custom workflows are `scale_vnfs`, `config_vnfs`, or any other of the tasks referenced on this page.