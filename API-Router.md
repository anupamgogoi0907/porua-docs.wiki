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
| config-ref | HTTP/s Server configuration.  |true|

## Actions
| Action  | Description |
| ------------- | ------------- |
| Generate  |On clicking generate button, the Swagger specification will be parsed and API classes will be generated.  |
| Save  | Saves the configuration of the router.  |

# Router Server Configuration
To execute the API Router it must be provided with a server configuration.
<p align="left">
  <img height="600" width="600" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/router/api-router.png?raw=true"/>
</p>