The **Function Lifecycle Manager** (**FLM**) is the MANO plugin that manages the lifecycle events of each VNF. The FLM waits for instructions from the Service Lifecycle Manager (SLM) to execute such events. The following workflows are supported by the FLM, and can be triggered by the SLM:

* [Deploy a VNF](Function-Lifecycle-Management#deploy-a-vnf)  
* [Start a VNF](Function-Lifecycle-Management#start-a-vnf)  
* [Configure a VNF](Function-Lifecycle-Management#configure-a-vnf)  
* [Stop a VNF](Function-Lifecycle-Management#stop-a-vnf)  
* [Scale a VNF](Function-Lifecycle-Management#scale-a-vnf)  

Starting, stopping, configuring and scaling a VNF is done through an FSM. The API for the FLM - FSM interaction can be found [here](Function-Lifecycle-Management#flm-fsm-api)

When deploying the FLM, the following ENV parameters can be set:

* `url_vnfr_repository`: the link to the database where the function records are stored/retrieved from
* `url_gk_api`: the link to the gatekeeper API, where descriptors can be retrieved from
* `url_monitoring_server`: the link to the monitoring server, where monitoring instructions are posted
* `broker_host`: the link to the RabbitMQ message broker

# Deploy a VNF

To deploy a VNF, the FLM uses:

* [this](Specific-Management-Registry) API with the SMR to instruct it to onboard and deploy the VNFs  
* [this](Usage#to-deploy-a-vnf) API with the Infrastructure Adaptor to instruct it to deploy the VNF  
* [this](Usage#service-and-function-record-rest-api) API to store the function record in the repository  

The FLM listens on the `mano.instances.create` topic for instructions to deploy a VNF. This communication has the following characteristics.

## Request

This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : A dictionary with the descriptor of the VNF that needs to be deployed
* `id`: The instance id of the VNF
* `vim_uuid`: The id of the VIM that the VNF should be deployed on
* `serv_id`: The service instance id of the service that the VNF belongs to

## Response

When finished, the FLM sends a resonse to the SLM request. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `error`: `None` if the deployment was successful, a string if an error occurred
* `vnfr`: a dictionary with the record of the deployed VNF

# Start a VNF

The FLM listens on the `mano.function.start` topic for instructions to start a VNF. This communication has the following characteristics.

## Request

This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : A dictionary with the descriptor of the VNF that needs to be deployed
* `vnf_id`: The instance id of the VNF
* `data`: A dictionary with payload to be sent to the start FSM
* `serv_id`: The service instance id of the service that the VNF belongs to

## Response

When finished, the FLM sends a resonse to the SLM request. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `error`: `None` if the deployment was successful, a string if an error occurred
* `vnf_id`: To indicate for which VNF the response is

# Stop a VNF

The FLM listens on the `mano.function.stop` topic for instructions to stop a VNF. This communication has the following characteristics.

## Request

This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : A dictionary with the descriptor of the VNF that needs to be deployed
* `vnf_id`: The instance id of the VNF
* `data`: A dictionary with payload to be sent to the stop FSM
* `serv_id`: The service instance id of the service that the VNF belongs to

## Response

When finished, the FLM sends a resonse to the SLM request. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `error`: `None` if the deployment was successful, a string if an error occurred
* `vnf_id`: To indicate for which VNF the response is

# Scale a VNF

The FLM listens on the `mano.function.scale` topic for instructions to start a VNF. This communication has the following characteristics.

## Request

This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create` *@tsonen: is this topic the right one?*

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : A dictionary with the descriptor of the VNF that needs to be deployed
* `vnf_id`: The instance id of the VNF
* `data`: A dictionary with payload to be sent to the scale FSM
* `serv_id`: The service instance id of the service that the VNF belongs to

*@tsonen: how does the FSM know if it's scaling out or in?*

## Response

When finished, the FLM sends a resonse to the SLM request. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `error`: `None` if the deployment was successful, a string if an error occurred
* `vnf_id`: To indicate for which VNF the response is

# Configure a VNF

The FLM listens on the `mano.function.configure` topic for instructions to start a VNF. This communication has the following characteristics.

## Request

This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : A dictionary with the descriptor of the VNF that needs to be deployed
* `vnf_id`: The instance id of the VNF
* `data`: A dictionary with payload to be sent to the configure FSM
* `serv_id`: The service instance id of the service that the VNF belongs to

## Response

When finished, the FLM sends a resonse to the SLM request. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `error`: `None` if the deployment was successful, a string if an error occurred
* `vnf_id`: To indicate for which VNF the response is

# FLM FSM API

In order to start, stop, configure or scale a VNF, the FLM will try to contact an FSM. If no such FSM is provided, the FLM will reject the request and inform the SLM that no such event could take place. The FLM - FSM communication goes as follows:

The FLM listens on the `mano.function.configure` topic for instructions to start a VNF. This communication has the following characteristics.

## Request

This request is sent on the topic `generic.fsm.<VNF_instance_uuid>` and requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `fsm_type` : A string that indicates which type (start, stop, configure or scale) of FSM is contacted
* `content`: A dictionary with data for the FSM

## Response

After sending the request, the FLM will be expecting a response. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: 'COMPLETED' in case of a successful life cycle event
* `error`: `None` in case of status 'COMPLETED', otherwise a string