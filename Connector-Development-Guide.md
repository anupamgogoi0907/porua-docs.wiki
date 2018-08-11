# Introduction

The framework comes with a Maven plugin to easily create custom connectors. The custom connectors can be easily deployed in the Porua runtime. Please follow this guide to create custom connectors.

# An Important Note
Currently, there are two phases in Connector development.
* Connector logic development.
* Packaging the connector as a palette for the Eclipse plugin.

And the most exciting thing is that all the above things happen in the same piece of code. Only needs to execute different Maven goals.

_Note: In future releases, this functionality will be improved. With only one goal execution of Maven, all the steps will be performed._

# Connector Archetype
The connector project starts with a Maven archetype. Here is the example,
```
mvn -B archetype:generate \
  -DarchetypeGroupId=com.porua \
  -DarchetypeArtifactId=archetype-connector-archetype \
  -DarchetypeVersion=1.0.0 \
  -DgroupId=com.demo \
  -DartifactId=my-connector
```
It creates a simple Maven project.

# Connector
The connector is a simple Java class that extends from **MessageProcessor** abstract class.

To make the class a Connector it must be annotated with **@Connector** annotation.
The required arguments for the annotation are,

| Parameter  | Description |
| ------------- | ------------- |
| tagName  | The XML tag of the connector that will be reflected in the application configuration file.  |
| tagNamespace  | The namespace to which the connector belongs.  |
| tagSchemaLocation | Schema location of the tag. |
| imageName | The image for the connector. It will be reflected in the Eclipse plugin palette. The image must be stored in **src/main/resource** directory. Size of the image should be 64x64 pixels. |

Here is a simple example,
```
package com.custom.connector;

import com.porua.core.processor.MessageProcessor;
import com.porua.core.tag.ConfigProperty;
import com.porua.core.tag.Connector;
import com.porua.core.tag.ConnectorConfig;

@Connector(tagName = "con-one", 
	       tagNamespace = "http://www.connector.com/custom", 
	       tagSchemaLocation = "http://www.connector.com/custom/custom.xsd", 
	       imageName = "cow.png")
public class ConnectorOne extends MessageProcessor {

	@ConfigProperty
	private String msg;

	@ConnectorConfig(configName = "config-ref", tagName = "con-one-fonfig")
	private ConnectorOneConfig config;

	public String getMsg() {
		return msg;
	}

	public void setMsg(String msg) {
		this.msg = msg;
	}

	public ConnectorOneConfig getConfig() {
		return config;
	}

	public void setConfig(ConnectorOneConfig config) {
		this.config = config;
	}

}

```
## Annotations

The **@ConfigProperty** annotation has the following parameters,

| Parameter  | Description | Required |
| ------------- | ------------- |------------- |
| enumClass  | If the property is of list type  | false|

The **@ConnectorConfig** annotation has the following parameters,

| Parameter  | Description |Required |
| ------------- | ------------- |------------- |
| configName  | Name of the configuration.  |true|
| tagName  | Name of the xml tag.  |true|




Note: **Getter/Setter of all declared properties are mandatory.**

# Connector Configuration
The configuration parameters of the connector can be put in a separate class (although it can be put inside the connector class). Once the configuration is declared in a separate class, it must be linked to the connector. It can be done via **@ConnectorConfig** annotation.

Note: When a connector configuration is declared in a separate class the **name** property is required._ 
Here is a simple example,
```
package com.custom.connector;

import com.porua.core.tag.ConfigProperty;

public class ConnectorOneConfig {

	@ConfigProperty
	private String name;

	@ConfigProperty
	private String host;

	@ConfigProperty
	private int port;

	@ConfigProperty(enumClass = METHODS.class)
	private String method;

	enum METHODS {
		GET, POST, DELETE, PUT
	}

	public String getHost() {
		return host;
	}

	public void setHost(String host) {
		this.host = host;
	}

	public int getPort() {
		return port;
	}

	public void setPort(int port) {
		this.port = port;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public String getMethod() {
		return method;
	}

	public void setMethod(String method) {
		this.method = method;
	}

}

```

Note: **Getter/Setter of all declared properties are mandatory.**



_Note: As the connector configuration belongs to the same namespace as the connector declaring namespace and schema location is not required._

# Connector Logic
The connector logic goes inside the ``` void process() ``` method.
```
@Override
public void process() {
    poruaContext.setPayload("Hello");
    super.process();
}
```
