Placement executive is the entry point of all placement **Service Specific Managers** (**SSMs**). It exposes APIs to placement SSMs so that they can send/receive messages to/from other MANO plugins. For each service, placement executive exposes a single API (i.e., provided in a dedicated RabbitMQ virtual host) which can be used by all SSMs belonging to that service. This isolates SSM messages owned by different services and ultimately reduces the security risk of letting SSM insert arbitrary workflow into the MANO framework.

### APIs:
The followings are the APIs exposed by Placement Executive:

#### Placement Request:

Topic: `placement.executive.request`

This is a MANO internal API that can be used by MANO plugins to request placement decision.

#### Placement response:

Topic: `placement.ssm.{Service UUID}`

This API can be used by placement SSM to send/receive messages from/to MANO plugins. The service UUID field of the topic the UUID of the service that the SSM belongs to. 