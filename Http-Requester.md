# Introduction 
Http requester connector is based on [Grizzly](https://javaee.github.io/grizzly/).The implementation source code can be found [here](https://github.com/anupamgogoi0907/porua-connectors/tree/master/porua-http).

# Usage
To use this module the following dependency must be provided to the [project](https://github.com/anupamgogoi0907/porua-docs/wiki/Configuration).
```
<dependency>
   <groupId>com.porua</groupId>
   <artifactId>porua-http</artifactId>
   <version>1.0.0</version>
</dependency>
```
Note that the ESB is not providing any connector/component itself. So, you need to inject the dependencies manually to the application project.

# Http Requester Component

<p align="left">
<img height="500" width="400" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-requester.png?raw=true" />
</p>

# Configuration

<p align="left">
<img height="500" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/http/http-requester-config.png?raw=true" />
</p>

## Field description
| Field  | Description | Required |
| ------------- | ------------- | ------------- |
| path  | Base path. The default is /  | true
| port  | Port of the remote server. Provide 0 to skip it  |true |
| name  | Name of the configuration.  | true|
| host  | Hostname of the remote server  | true|
| headersfile  | The path to the header properties file under **resource** directory    | false|
| paramsfile  | The path to the parameter properties file under **resource** directory    | false|

A typical example of **headersfile** is shown below,
```
query.param.grant_type=password
query.param.client_id=3MVG9g9rbsTkKnAV7A0E19J39nfVZmiaA1qtrtpbblOdpRBx5Z7H7HYqTstaEbmrpKDeVVBcPAr9rnbjHGyNY
query.param.client_secret=7961549236716887033
query.param.username=anupamgogoi0907@gmail.com
query.param.password=PASSWORD

header.name.Authorization=12333
```
All query param starts with prefix **query.param**. In the same way all header starts with prefix **header.name**