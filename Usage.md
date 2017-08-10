To use the MANO Framework, first follow [Building and Deploying the MANO Framework](Building-and-deploying-the-MANO-framework) to set it up.

Next, the MANO Framework provides/requires the following [northbound](Usage#Northbound-API) and [southbound](Southbound-API) API's.

# Northbound API

The MANO Framework is reachable on two topics on the Service Platform message broker:

* `service.instances.create`: [To instantiate a new service](Usage#instantiate-a-new-service)  
* `service.instance.terminate`: [To terminate a running service](Usage#terminate-a-running-service)  

## Instantiate a new service

### Request

To instantiate a new service, send a message on the `service.instances.create` topic. This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `NSD` : the network service descriptor
* `VNFD1`: the first network function descriptor
* ...
* `VNFDx`: the x-th network functon descriptor

Each of these descriptors requires an `uuid` field that serves as a descriptor reference.

### Response

The MANO Framework will send two responses to this message on the same topic. A first response directly after receiving the request, to indicate that it was received, and whether the workflow was started. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: either `INSTANTIATING` or `ERROR`, to indicate whether the workflow was started or rejected
* `error`: `None` in case of no error, a string when there was an error
* `timestamp`: the time when the response was sent

If the `status` in this message was `INSTANTIATING`, the MANO Framework will send an additional message at the end of the workflow. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: either `READY` or `ERROR`, to indicate whether the workflow was successful or failed
* `error`: `None` in case of no error, a string when there was an error
* `timestamp`: the time when the response was sent
* `nsr`: a dictionary with the generated service record, in case there was no error
* `vnfrs`: a list of dictionaries with the generated function records, in case there was no error

## Terminate a running service

### Request

To terminate a running service, send a message on the `service.instance.terminate` topic. This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.create`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `instance_id` : the service instance id of the service that needs to be terminated

### Response

The MANO Framework will send two responses to this message on the same topic. A first response directly after receiving the request, to indicate that it was received, and whether the workflow was started. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: either `TERMINATING` or `ERROR`, to indicate whether the workflow was started or rejected
* `error`: `None` in case of no error, a string when there was an error
* `timestamp`: the time when the response was sent

If the `status` in this message was `TERMINATING`, the MANO Framework will send an additional message at the end of the workflow. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: either `READY` or `ERROR`, to indicate whether the workflow was successful or failed
* `error`: `None` in case of no error, a string when there was an error
* `timestamp`: the time when the response was sent

# Southbound API

To operate correctly, the MANO Framework requires an interface with a VIM abstractor, in the case of SONATA implemented in the Infrastructure Adaptor (son-sp-infrabstract). The MANO Framework sends on the following topics:

`infrastructure.function.deploy`: [To deploy a VNF](Usage#Southbound-API#To-deploy-a-VNF)
`infrastructure.service.remove`: [To remove a service]
`infrastructure.management.compute.list`: [To request topology information]
`infrastructure.service.prepare`: [To announce a new service]
`infrastructure.service.chain.configure`: [To chain VNFs in a service]
`infrastructure.service.chain.deconfigure`: [To unchain VNFs in a service]
`infrastructure.service.wan.configure`: [To configure the WAN for a service]
`infrastructure.service.wan.deconfigure`: [To unconfigure the WAN for a service]

## To deploy a VNF

### Request

To deploy a VNF, the MANO Framework will send a message on the `infrastructure.function.deploy` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `infrastructure.function.deploy`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `vnfd` : a dictionary with the descriptor of the VNF that needs to be deployed. This dictionary is to be extended with the `instance_uuid` field that indicate the instance id of the VNF
* `vim_uuid`: The uuid of the VIM on which the VNF needs to be deployed
* `service_intance_uuid`: The instance uuid of the service of which the VNF is part

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful deployment
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string
* `vnfr`: a dictionary with configuration information of the deployed VNF

