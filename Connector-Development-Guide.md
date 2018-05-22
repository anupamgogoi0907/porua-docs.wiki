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

# Connector Code
The connector is a simple Java class that extends from [MessageProcessor](https://raw.githubusercontent.com/anupamgogoi0907/porua-esb/master/porua/porua-core/src/main/java/com/porua/core/processor/MessageProcessor.java)

To make the class a Connector it must be annonated with [@Connector](https://github.com/anupamgogoi0907/porua-esb/blob/master/porua/porua-core/src/main/java/com/porua/core/tag/Connector.java) annotation
The required arguments for the annotation are,


