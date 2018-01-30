This sample demonstrates how to register a DXL service to receive `Request`
messages and send back `Response` messages from Node-RED. The payloads in the
`Request` and `Response` messages received from the DXL fabric are printed
to the Node-RED `debug` tab.

Prior to loading this sample, make sure that you have completed the completed
the client configuration prerequisites in the
[configuration example](Client-Configuration).

### Importing the Sample

To import the `dxl-service-example`, perform the following steps:

1. In the upper-right corner of the Node-RED UI, press the `side menu` button. 

1. In the menu drop-down list, select
   `Import` &rarr; `Examples` &rarr; `dxl` &rarr; `dxl-service-example`.
   
   In the flow editor, a new tab, `DXL Service Example`, should be loaded with
   nodes which look similar to the following:
   
   ![DXL Service Example After Import](images/dxl-service-example-after-import.png)

### Running the Sample
   
1. To deploy the flow, press the `Deploy` button in the upper-right corner
   of the screen. If Node-RED is able to properly connect to the DXL fabric, a
   green dot with the word `connected` should appear under each of the DXL
   nodes:
   
   ![DXL Service Example After Deploy](images/dxl-service-example-after-deploy.png)

2. To exercise the flow, double-click on the `Set 'ping' payload for request`
   node.

### Output

The following output should appear in the Node-RED `debug` tab:

   ![DXL Service Example Debug Output](images/dxl-service-example-debug-output.png)

### Nodes in the Sample Flow

The flow exercises the nodes below. Screenshots with relevant configuration
from the node's edit dialog appear along with a description of each node.

#### Set 'ping payload for request'

This is an `inject` input node which starts the flow. This node injects the
text "ping" as the message `payload`. 

   ![DXL Service Example Node 1](images/dxl-service-example-node-1.png)

#### Send request to DXL fabric

This is a `dxl request` function node. This node connects to the DXL fabric and
sends a DXL `Request` message with the configured topic,
"/isecg/sample/mybasicservice". The request message contains the `payload` set by
the previous node.
 
   ![DXL Service Example Node 2](images/dxl-service-example-node-2.png)

The `Return` field is set to "a UTF-8 string" to indicate that the payload for
the response should be set into the flow message as a UTF-8 string decoded from
the raw binary payload in the response message.

#### Receive service request from DXL fabric

This is a `dxl service` input node. This node connects to the DXL fabric and
registers a service with a `service type` of "myService". The service registers
to receive requests made to the "/isecg/sample/mybasicservice" `topic`. 

When a request is received, a message containing the `payload` from the request
is injected as a message into a new flow. The flow message also includes a copy
of the full DXL request content in the `dxlRequest` key in the message. This
is used later in the flow by a `dxl response` node to determine which request
that the response corresponds to.    

   ![DXL Service Example Node 3](images/dxl-service-example-node-3.png)

The `Payload type` field is set to "a UTF-8 string" to indicate that the payload
for the request should be set into the flow message as a UTF-8 string decoded
from the raw binary payload in the request message.

#### Output payload from request

This is a `debug` output node. This node outputs the `payload` from
the message injected by the
[DXL service output](#receive-service-request-from-dxl-fabric) node. The output
should be the payload from the request.

   ![DXL Service Example Request Debug Node](images/dxl-example-debug-node-payload.png)

#### Set 'pong' payload for response

This is a `change` function node. This node changes the `payload` field from
the message injected by the
[DXL service output](#receive-service-request-from-dxl-fabric) node to "pong".

   ![DXL Service Example Node 4](images/dxl-service-example-node-4.png)

#### Send response to DXL fabric

This is a `dxl response` output node. This node connects to the DXL fabric and
sends a response for the `dxlRequest` that the node receives. The response
message contains the `payload` set by the previous node.

   ![DXL Service Example Node 5](images/dxl-service-example-node-5.png)

#### Output payload from response

This is a `debug` output node. This node outputs the `payload` from
the message injected by the [DXL request function](#send-request-to-dxl-fabric)
node. The output should be the payload from the response to the DXL request.

   ![DXL Service Example Request Debug Node](images/dxl-example-debug-node-payload.png)
