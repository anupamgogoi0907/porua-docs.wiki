# Introduction

The framework comes with a Maven plugin to easily create custom connectors. The custom connectors can be easily deployed in the Porua runtime. Please follow this guide to create custom connectors.

# An Important Note
Currently, there are two phases in Connector development.
* Connector logic development.
* Packaging the connector as a palette for the Eclipse plugin.

And the most exciting thing is that all the above things happen in the same piece of code. Only needs to execute different Maven goals.

_Note: In future releases this functionality will be improved. With only one goal execution of Maven all the steps will be performed._

# Connector Archetype
The connector project starts with a Maven archetype. Here is the example,
```
mvn -B archetype:generate \
  -DarchetypeGroupId=com.porua \
  -DarchetypeArtifactId=archetype-connector-archetype \
  -DgroupId=com.demo \
  -DartifactId=my-connector
```
It creates a simple Maven project.

# Connector
The connector is a simple Java class that extends from [MessageProcessor](https://raw.githubusercontent.com/anupamgogoi0907/porua-esb/master/porua/porua-core/src/main/java/com/porua/core/processor/MessageProcessor.java)

To make the class a Connector it must be annotated with [@Connector](https://github.com/anupamgogoi0907/porua-esb/blob/master/porua/porua-core/src/main/java/com/porua/core/tag/Connector.java) annotation.
The required arguments for the annotation are,

| Parameter  | Description |
| ------------- | ------------- |
| tagName  | The xml tag of the connector that will be reflected in the application configuration file.  |
| tagNamespace  | The namespace to which the connector belongs.  |
| tagSchemaLocation | Schemalocation of the tag. |
| imageName | The image that for the connector. It will be reflected in the Eclipse plugin palette. The image must be stored in **src/main/resource** directory |

Here is a simple example,
```
package com.custom.connector;

import com.porua.core.processor.MessageProcessor;
import com.porua.core.tag.Connector;
import com.porua.core.tag.ConnectorConfig;

@Connector(tagName = "con-one", tagNamespace = "http://www.connector.com/custom", tagSchemaLocation = "http://www.connector.com/custom/custom.xsd", imageName = "hello.png")
public class ConnectorOne extends MessageProcessor {
	private String name;

	@ConnectorConfig(configName = "config-ref", tagName = "con-one-fonfig")
	private ConnectorOneConfig config;

	
	@Override
	public void process() {
		poruaContext.setPayload("Hello");
		super.process();
	}
	
	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public ConnectorOneConfig getConfig() {
		return config;
	}

	public void setConfig(ConnectorOneConfig config) {
		this.config = config;
	}

}

```
Note: **Getter/Setter of all declared properties are mandatory.**

# Connector Configuration
The configuration parameters of the connector can be put in a separate class (although it can be put inside the connector class). Once the configuration is declared in a separate class, it must be linked to the connector. It can be done via [@ConnectorConfig](https://github.com/anupamgogoi0907/porua-esb/blob/master/porua/porua-core/src/main/java/com/porua/core/tag/ConnectorConfig.java) annotation.

_Note: When a connector configuration is declared in a separate class the **name** property is required._ 
Here is a simple example,
```
package com.custom.connector;

public class ConnectorOneConfig {

	private String name;
	private String host;
	private int port;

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

}
```
Note: **Getter/Setter of all declared properties are mandatory.**

The [@ConnectorConfig](https://github.com/anupamgogoi0907/porua-esb/blob/master/porua/porua-core/src/main/java/com/porua/core/tag/ConnectorConfig.java) annotation has the following required parameters,

| Parameter  | Description |
| ------------- | ------------- |
| configName  | Name of the configuration.  |
| tagName  | Name of the xml tag.  |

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
