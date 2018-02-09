Before installing the Node-RED OpenDXL contribution package, first navigate in a
command shell to the user directory which you have configured for Node-RED. The
`.node-red` directory under the user's `HOME` directory is the default user
directory for Node-RED.

For Mac and Linux-based operating systems, run the following command:

```sh
cd ~/.node-red
```

For Windows, run the following command:

```sh
cd %HOMEPATH%\.node-red
```

To install the Node-RED OpenDXL contribution package via
[npm](https://www.npmjs.com/), run the following command:

```sh
npm install @opendxl/node-red-contrib-dxl --save
```

After you restart Node-RED and browse to the Node-RED web interface, you should
see several "dxl" nodes in the left column:

![DXL Nodes](images/dxl-nodes.png)

For more information, see the
[Node-RED Configuration](https://nodered.org/docs/configuration) documentation.
