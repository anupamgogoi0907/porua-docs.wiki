# Introduction 
Http requester connector is based on [Grizzly](https://javaee.github.io/grizzly/)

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

# Http Requester Component

<p align="left">
<img height="800" width="700" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-requester.png?raw=true" />
</p>

# Configuration

<p align="left">
<img height="800" width="700" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-requester-config.png?raw=true" />
</p>

## Field description
| Field  | Description | Required |
| ------------- | ------------- | ------------- |
| path  | Base path. The default is /  | true
| port  | Port of the remote server. Provide 0 to skip it  |true |
| name  | Name of the configuration.  | true|
| host  | Host name of the remote server  | true|
| headersfile  | The path to the header properties file under **resource** directory    | false|
| paramsfile  | The path to the parameter properties file under **resource** directory    | false|