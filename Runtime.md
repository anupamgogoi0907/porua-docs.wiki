# Porua Runtime
The whole ESB is developed in Java language. The core of the runtime is based on Spring. The runtime can be executed as Standalone as well as from inside the Eclipse. 

# Porua Application 
A Porua application is a simple java project created from a [maven archetype](https://github.com/anupamgogoi0907/porua-docs/wiki/Application-Development). Porua applications are configured and packaged and deployed in the Porua Runtime so that the runtime can process the inbound messages. A Porua application is an XML based configuration in which all the necessary connectors/components are configured. 