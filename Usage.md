To use the MANO Framework, first follow [Building and Deploying the MANO Framework](Building-and-deploying-the-MANO-framework) to set it up.

Next, the MANO Framework provides/requires the following [northbound](Usage#northbound-api) and [southbound](Usage#southbound-api) API's.

# Northbound API

The MANO Framework is reachable on two topics on the Service Platform message broker:

* `service.instances.create`: [To instantiate a new service](Usage#instantiate-a-new-service)  
* `service.instance.terminate`: [To terminate a running service](Usage#terminate-a-running-service)  
* `service.instance.scale`: [To scale a running service](Usage#scale-a-running-service)  

The Gatekeeper is usually the consumer of this API.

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

## Scale a running service

### Request

To scale a running service, send a message on the `service.instance.scale` topic. This message requires the following header fields:

* `app_id`: to indicate the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `service.instances.scale`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `scaling_type` : what type of scaling you want. Currently, only `addvnf` and `removevnf` are supported
* `service_instance_id`: The id of the service that requires scaling
* `vnfd_id`:  The id of the VNFD of the VNF that needs to be scaled (only for `addvnf` scaling_type)
* `vnf_id`: The id of the VNF that needs to be scaled down (only for `removevnf` scaling_type)
* `constraints` (optional): A dictionary with the following keys
  * `vim_id`: The id of the VIM that the new VNF should be deployed on (optional for `addvnf` scaling_type)

Example:
```
---
scaling_type: 'addvnf'
service_instance_id: 33b4d018-d19c-46b0-9aad-c1e0cb54c4d5
vnfd_id: 9c4d18c2-a31c-43b6-bda5-f9976a88ab2d
constraints:
  vim_id: 1111-22222222-33333333-4444
```

### Response

The MANO Framework will send two responses to this message on the same topic. A first response directly after receiving the request, to indicate that it was received, and whether the workflow was started. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `status`: either `SCALING` or `ERROR`, to indicate whether the workflow was started or rejected
* `error`: `None` in case of no error, a string when there was an error

If the `status` in this message was `SCALING`, the MANO Framework will send an additional message at the end of the workflow. This message will have the following headers:

* `app_id`: To indicate which MANO Framework plugin (the SLM) responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* workflow: `addvnf` | `removevnf`
* status: `READY` | `ERROR`
* error: null | string to indicate possible error
* duration: Duration of the scaling workflow
* nsr: The NSR
* vnfrs: List of VNFRs

# Southbound API

To operate correctly the MANO Framework requires an interface with a VIM abstraction, so it can deploy VNFs and set chains between them up. In the case of SONATA, this is the [Infrastructure Adaptor](https://github.com/sonata-nfv/son-sp-infrabstract). The MANO Framework expects a response from the Infrastructure Adaptor on the following topics:

`infrastructure.function.deploy`: [To deploy a VNF](Usage#to-deploy-a-vnf)  
`infrastructure.service.remove`: [To remove a service](Usage#to-remove-a-service)  
`infrastructure.management.compute.list`: [To request topology information](Usage#to-request-topology-information)  
`infrastructure.service.prepare`: [To announce a new service](Usage#to-announce-a-new-service)  
`infrastructure.service.chain.configure`: [To chain VNFs in a service](Usage#to-chain-vnfs)  
`infrastructure.service.chain.deconfigure`: [To unchain VNFs in a service](Usage#to-unchain-vnfs)  
`infrastructure.service.wan.configure`: [To configure the WAN for a service](Usage#to-configure-the-wan)  
`infrastructure.service.wan.deconfigure`: [To unconfigure the WAN for a service](Usage#to-deconfigure-the-wan)  

The MANO Framework will try to store and update records for the services and VNFs it deploys. The MANO Framework expects that a [REST API](Usage#service-and-function-record-rest-api) is provided to do so.

The MANO Framework will instruct a Monitoring Manager to start monitoring a deployed VNF through a [REST API](Usage#monitoring-rest-api).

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

## To remove a service

### Request

To remove a service, the MANO Framework will send a message on the `infrastructure.service.remove` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response, in this case `infrastructure.function.deploy`

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `instance_uuid` : The uuid of the service instance that needs termination

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful termination
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string

## To request topology information

### Request

To obtain topology information, the MANO Framework will send a message on the `infrastructure.management.compute.list` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is empty.

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary containing data on the topology of the infrastructure.

## To announce a new service

### Request

To announce a new service, the MANO Framework will send a message on the `infrastructure.service.prepare` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `instance_id` : The uuid of the service instance that needs to be announced
* `vim_list` : A list of dictionaries. Each dictionary has a `uuid` key with as tring as value to indicates a VIM, and a key `vm_images` that contains a list of new dictionaries. Such a dictionary has a key `image_uuid` that contains a string indicating the uuid of a VM image, and a key `url` that indicates where this image can be found.

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful announcement
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string

## To chain VNFs

### Request

To chain VNFs in a service, the MANO Framework will send a message on the `infrastructure.service.chain.configure` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `service_instance_id` : The uuid of the service instance that needs chaining
* `nsd` : a dictionary with the service descriptor
* `vnfds` : a list with dictionaries of the VNF descriptors
* `vnfrs` : a list with dictionaries with VNF records
* `nap` : a dictionary with the network attachment points. This dictionary has two keys, `ingress` and `egress`. The value of each key is a list of dictionary. Each dictionary has two keys, `location` and `ip`, both strings that indicate a physical location and an IP address.

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful chaining
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string


## To unchain VNFs

### Request

To unchain VNFs in a service, the MANO Framework will send a message on the `infrastructure.service.chain.deconfigure` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `service_instance_id` : The uuid of the service instance that needs to be unchained

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful deconfiguration
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string


## To configure the WAN

### Request

To configure the WAN of a service, the MANO Framework will send a message on the `infrastructure.service.wan.configure` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `service_instance_id` : The uuid of the service instance that needs configuration
* `vim_list` : A list of dictionaries. Each dictionary has two keys, `uuid` and `order`. `uuid` requires a string that indicates a VIM uuid and `order` indicates the position in which this VIM is addressed by traffic in the service, with the first VIM having `order = 0`.
* `nap` : a dictionary with the network attachment points. This dictionary has two keys, `ingress` and `egress`. The value of each key is a list of dictionaries. Each dictionary has two keys, `location` and `ip`, both strings that indicate a physical location and an IP address.

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful configuration
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string

## To deconfigure the WAN

### Request

To deconfigure the WAN of a service, the MANO Framework will send a message on the `infrastructure.service.wan.configure` topic. This message requires the following header fields:

* `app_id`: to indicate which MANO plugin is the sender of the message
* `correlation_id`: a correlation id for the message
* `reply_to`: the topic on which the sender expects a response.

The payload of the request is a yaml encoded dictionary that should include the following fields:

* `service_instance_id` : The uuid of the service instance that needs deconfiguration

### Response

The MANO Framework expects a response with the following headers:

* `app_id`: To indicate which component responded
* `correlation_id`: The same correlation id as in the request

The payload of the message is a yaml encoded dictionary with the following fields:

* `request_status`: 'COMPLETED' in case of a successful deconfiguration
* `message`: `None` in case the `status` is 'COMPLETED', otherwise a string

## Service and function record REST API

The MANO Framework tries to store and update service and function records through a REST API. The URLs for these REST APIs are provided to the Service Lifecycle Manager and Function Lifecycle Manager through the ENV parameters `url_nsr_repository` and `url_vnfr_repository` when they get deployed. When a new service or function is instantiated, the MANO Framework generates a record for it in accordance with [son-schema](https://github.com/sonata-nfv/son-schema). The MANO Framework then `POSTS` this record on the provided URL. To update a record, the MANO Framework adapts the record and `PUT` it on the following url `<provided_url>/<record_uuid>`. The MANO Framework `GET` a list of all the records on `<provided_url>` and a specific record on `<provided_url>/<record_uuid>`.

## Monitoring REST API

If monitoring instructions are included in the descriptor of a VNF, the MANO Framework will try to instruct a Monitoring Manager to start monitoring the VNF once it is deployed. The MANO Framework does this by generating a message and `POST` it on the url provided to the service Lifecycle Manager during deployment as ENV parameter `url_monitoring_server`. To stop monitoring a service, the MANO Framework will `DELETE` on `<provided_url>/<service_uuid>`.