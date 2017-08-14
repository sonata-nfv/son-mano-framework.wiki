## Overview

MANO plugins are the main components of the MANO framework, they are under the control of the platform operator. To keep track of the connected MANO plugins, the ''plugin manager'' component is used, which is a plugin-like component that communicates with other plugins over the broker and offers a management interface. The plugin manager does not provide functionalities related to service management or orchestration tasks and is only responsible for managing MANO plugins as such.

The following figure shows the high-level architecture of the SONATA MANO framework and how the plugin manager integrates into it. It shows that the plugin manager communicates over the message broker using AMQP just like any other plugin. It also shows a REST-based management interface that is used by a simple command line interface (CLI) tool that can be used by the platform operator.

![PM Design](https://github.com/sonata-nfv/son-mano-framework/wiki/fig/pm_design.png)

## Features
The plugin manager implements the functionalities described below.

### Plugin registration and deregistration
After a plugin is authenticated to the broker, it is allowed to exchange messages with it. Additionally, it has to register itself to the plugin manager so that the system becomes aware of its presence. This registration procedure uses the standard publish/subscribe mechanism on a dedicated ''registration'' topic over which each authenticated plugin can publish and the plugin manager subscribes.

### Bookkeeping
An additional functionality of the plugin manager is maintaining records of active plugins and their current state. Each plugin can query the plugin manager to obtain information about available plugins in the system. Additionally, the plugin manager broadcasts important system changes to all plugins, e.g., if a new plugin is added to the system.

### Monitoring
All plugins are executed as independent entities that can fail. The plugin manager is responsible for monitoring the system and check for failed plugins that do not respond anymore. If it detects a failed plugin, it can generate events to inform other components about the issue. This functionality is implemented by a publish/subscribe based heartbeat mechanism.

### Management
The plugin manager must offer an interface to the platform operator to control and monitor plugins that are connected to the platform. This interface should also allow to manipulate the lifecycle of these plugins. It should, in particular, allow a platform operator to remove plugins from the platform or deactivate (pause) them.

## Internal Architecture
The plugin manager consists of several small components shown in the following figure. It is based on our ''base plugin framework'' described and uses the ''base plugin's'' messaging layer to communicate with the broker. As a result, the plugin manager behave pretty much like a normal MANO plugin but it does not register or deregister to itself.

The package of the plugin manager project contains a central component, called ''SonPluginManager'' that implements the entire plugin management logic. It receives all registration requests from MANO plugins and creates the corresponding records in the ''Model'' component. This ''Model'' component is based on the ''mongoengine'' library and connects to a MongoDB instance in which all plugin records are persistently stored. This allows the plugin manager to be restarted without loosing information about the platform's system state.

![PM Detail](https://github.com/sonata-nfv/son-mano-framework/wiki/fig/pm_detail.png)

### Data Model

The following table shows the data model for a plugin record in the plugin manager's database.

| Field name     | NameField tpye | Comment |
|----------------|----------------|---------|
| uuid           | String         | unique  |
| name           | String         | -       |
| version        | String         | -       |
| description    | String         | -       |
| state          | String         | -       |
| registered_at  | DateTime       | -       |
| last_heartbeat | DateTime       | -       |

## APIs

### Broker API

The AMQP API used for plugin management tasks is defined as follows.

#### Topic: `platform.management.plugin.register`

Request:

* `app_id`: plugin name
* `content_type`: 'application/json'
* `reply_to`: response topic
* `correlation_id`: UUID to match reply to request
* `name`: plugin name
* `version`: plugin version
* `descriptions`: plugin description

Response:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'
* `correlation_id`: UUID to match reply to request
* `uuid`: UUID that identifies the registered plugin in the system (generated on registration request)
* `status`: OK|ERROR
* `error`: error details or None

#### Topic: `platform.management.plugin.deregister`

Request:

* `app_id`: plugin name
* `content_type`: 'application/json'
* `reply_to`: response topic
* `correlation_id`: UUID to match reply to request
* `uuid`: UUID to identify the plugin

Response:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'
* `correlation_id`: UUID to match reply to request
* `status`: OK|ERROR

#### Topic: `platform.management.plugin.status`

Notification:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'
* `timestamp`: timestamp
* `plugin_dict`: JSON dict with records of all active plugins

#### Topic: `platform.management.plugin.{PID}.heartbeat`

The `{PID}` field in the topic has to be filled with the UUID assigned to the plugin during registration.

Notification:

* `app_id`: plugin name
* `content_type`: 'application/json'
* `uuid`: plugin's UUID
* `state`: READY | RUNNING | PAUSED | FAILED

#### Topic: `platform.management.plugin.{PID}.lifecycle.start`

The `{PID}` field in the topic has to be filled with the UUID assigned to the plugin during registration.

Notification:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'

#### Topic: `platform.management.plugin.{PID}.lifecycle.pause`

The `{PID}` field in the topic has to be filled with the UUID assigned to the plugin during registration.

Notification:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'

#### Topic: `platform.management.plugin.{PID}.lifecycle.stop`

The `{PID}` field in the topic has to be filled with the UUID assigned to the plugin during registration.

Notification:

* `app_id`: sonata-plugin-manager
* `content_type`: 'application/json'

### RESTful Management API

The management interface for the platform operator is implemented as a RESTful interface based on the ''Flask'' and ''flask-restful'' library. 

<table>
<tr>
<th>Endpoint:</th>
<th>Method:</th>
<th>Body:</th>
<th>Response:</th>
<th>Description:</th>
</tr>

<tr>
<td>/api/plugins</td>
<td>GET</td>
<td>-</td>
<td>["uuid1", "uuid2"]</td>
<td>Receive a list containing UUIDs of all registered plugins in the system.</td>
</tr>

<tr>
<td>/api/plugins/:uuid</td>
<td>GET</td>
<td>-</td>
<td>{dict with status info}</td>
<td>Receive status information of the given plugin.</td>
</tr>

<tr>
<td>/api/plugins/:uuid</td>
<td>DELETE</td>
<td>-</td>
<td>-</td>
<td>Remotely shutdown a plugin.</td>
</tr>

<tr>
<td>/api/plugins/:uuid/lifecycle</td>
<td>PUT</td>
<td>{"target_state": "pause|start"}</td>
<td>-</td>
<td>Manipulate the lifecycle state of a plugin.</td>
</tr>

</table>

### Management CLI

* More details
    * `son-pm-cli -h`
* List all active plugins
    * `son-pm-cli list`
* Print info about specific plugin
    * `son-pm-cli info -u <uuid_of_plugin>`
* Remove (stop+disconnect) specific plugin
    * `son-pm-cli remove -u <uuid_of_plugin>`
* Trigger lifecycle change of a specific plugin
    * `son-pm-cli lifecycle-pause -u <uuid_of_plugin>`
    * `son-pm-cli lifecycle-start -u <uuid_of_plugin>` (automatically done after registration)