# Introduction

Http Listener is a simple implementation of [Grizzly](https://javaee.github.io/grizzly/) server. Currently, it supports only HTTP protocol. The implementation source code can be found [here](https://github.com/anupamgogoi0907/porua-connectors/tree/master/porua-http).

_TODO: HTTPS protocol features will be added soonn_

# Usage
To use this module the following dependency must be provided to the [project](https://github.com/anupamgogoi0907/porua-docs/wiki/Configuration).
```
<dependecy>
   <groupId>com.porua</groupId>
   <artifactId>porua-container</artifactId>
   <version>1.0.0</version>
</dependency>
```
Note that the ESB is not providing any connector/component itself. So, you need to inject the dependencies manually to the application project.

# Http Listener
Easy steps to configure the HTTP Listener,
<p align="left">
  <img height="800" width="800" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-listener.png?raw=true"/>
</p>

Click the **+** to add configuration detail as shown below.

# Http Configuration
<p align="left">
  <img height="800" width="800" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-listener-config.png?raw=true"
</p>

## Field description
| Field  | Description | Required |
| ------------- | ------------- | ------------- |
| path  | Base path. The default is /  | true
| port  | Port of the server. |true |
| name  | Name of the configuration.  | true|
| host  | Hostname of the remote server  | true|

# Conclusion
Once all the fields are filled hit **save** button to reflect the changes in the xml configuration.