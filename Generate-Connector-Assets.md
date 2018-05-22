# Introduction 
Once the connector implementation code is done we need to generate some extra classes so that it could be finally deployed in the Porua Runtime. All the assets can be generated using a Maven plugin.

# Maven Plugin
When a connector project is created from the Maven archetype the plugin configuration already comes with the pom.xml. Here is the plugin,
```
<?xml version="1.0" encoding="UTF-8"?>
<plugin>
   <groupId>com.porua</groupId>
   <artifactId>codegen-maven-plugin</artifactId>
   <version>1.0.0</version>
   <configuration>
      <pkg>com.custom.connector.generated</pkg>
      <connectors>
         <param>com.custom.connector.ConnectorOne</param>
      </connectors>
   </configuration>
</plugin>
```
The main configuration parameters of the plugin are,

| Parameter  | Description |
| ------------- | ------------- |
| pkg  | Define the name of the target package to where generated classes will go.  |
| connectors  | The connector class. (_Not the connector configuration class_)  |

# Maven Goals
Currently, there are four maven goals in the plugin.

| Plugin Goal  | Description |
| ------------- | ------------- |
| genjava  | This will generate all necessary java classes (Spring bean definition,handlers, Palette classes), spring handlers etc.  |
| genpalette  | This will generate only the Palette related classes.  |
| genxsd  | This will generate the xsd of the connector.  |
| genjar  | This will generate the palette jar. The jar can be directly dropped inside the **plugin** folder of the Porua standalone ESB. Then when you restart the Eclipse the connector will be availabe as a drag & drop palette component  |
