# Introduction
It simplifies the implementation of RESTful services. The router takes a Swagger (2.0.0) definition as the primary input.

# Configuration

<p align="left">
  <img height="600" width="600" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/router/api-router.png?raw=true"/>
</p>


## Field Description 
| Field  | Description |Required|
| ------------- | ------------- |-------------  |
| consolePath  | The path at which the Swager console will be located at. E.g. /console  |true|
| apiPath  | The path to the Swagger API. It should be located at the src/main/resources directory and must have yaml extension. E.g. api.yaml  |true|
| config-ref | HTTP/S Server configuration.  |true|

## Actions
| Action  | Description |
| ------------- | ------------- |
| Generate  |On clicking the generate button, the Swagger specification will be parsed and API classes will be generated.  |
| Save  | Saves the configuration of the router.  |

Note: When Generate button is clicked it takes a little time to parse the Swagger API file and create the necessary API class and compile. Once the process is done, all the resources described in the Swagger specification will be displayed in the format (OPERATION:PATH) in a table just below the Generate button as shown in the above figure.

# Router Server Configuration
To execute the API Router it must be provided with a server configuration.
<p align="left">
  <img height="500" width="600" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/router/api-router-config.png?raw=true"/>
</p>

## Field Description
| Field  | Description |Required|
| ------------- | ------------- |-------------  |
|serverPath  | The path at which the Swager server will be located at. E.g. /app  |true|
| port  | Http/s port of the server  |true|
| name | Identity of the server configuration.It is referenced in the API Router's **config-ref **element.  |true|
| protocol  | HTTP & HTTPS. For the time being the platform supports only HTTP protocol  |true|