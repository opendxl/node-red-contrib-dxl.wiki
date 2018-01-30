This sample demonstrates how send and receive `Event` messages from the DXL
fabric from Node-RED. The payload in the `Event` message received from the DXL
fabric is printed to the Node-RED `debug` tab.

Prior to loading this sample, make sure that you have completed the completed
the client configuration prerequisites in the
[configuration example](Client-Configuration).

### Importing the Sample

To import the `dxl-event-example`, perform the following steps:

1. In the upper-right corner of the Node-RED UI, press the `side menu` button. 

1. In the menu drop-down list, select
   `Import` &rarr; `Examples` &rarr; `dxl` &rarr; `dxl-event-example`.
   
   In the flow editor, a new tab, `DXL Event Example`, should be loaded with
   nodes which look similar to the following:
   
   ![DXL Event Example After Import](images/dxl-event-example-after-import.png)

### Running the Sample
   
1. To deploy the flow, press the `Deploy` button in the upper-right corner
   of the screen. If Node-RED is able to properly connect to the DXL fabric, a
   green dot with the word `connected` should appear under each of the DXL
   nodes:
   
   ![DXL Event Example After Deploy](images/dxl-event-example-after-deploy.png)

2. To exercise the flow, double-click on the `Set 'hello' payload for event`
   node.

### Output

The following output should appear in the Node-RED `debug` tab:

   ![DXL Event Example Debug Output](images/dxl-event-example-debug-output.png)

### Nodes in the Sample Flow

The flow exercises the nodes below. Screenshots with relevant configuration
from the node's edit dialog appear along with a description of each node.

#### Set 'hello payload for event'

This is an `inject` input node which starts the flow. This node injects the
text "hello" as the message `payload`. 

   ![DXL Event Example Node 1](images/dxl-event-example-node-1.png)

#### Send event to DXL fabric

This is a `dxl event publisher` output node. This node connects to the DXL
fabric and sends a DXL `Event` message with the configured topic,
"/isecg/sample/basicevent". The event message contains the `payload` set by the
previous node.
 
   ![DXL Event Example Node 2](images/dxl-event-example-node-2.png)

#### Receive event from DXL fabric

This is a `dxl event subscriber` input node. This node connects to the DXL
fabric and registers to receive events sent to the configured topic,
"/isecg/sample/basicevent". When an event is received, a message containing the
`payload` from the event is injected as a message into a new flow.

   ![DXL Event Example Node 3](images/dxl-event-example-node-3.png)

The `Payload type` field is set to "a UTF-8 string" to indicate that the payload
for the event should be set into the flow message as a UTF-8 string decoded from
the raw binary payload in the event message.

#### Output payload from event

This is a `debug` output node. This node outputs the `payload` from
the message injected by the
[DXL event subscriber](#receive-event-from-dxl-fabric) node. 

   ![DXL Event Example Debug Node](images/dxl-example-debug-node-payload.png)
