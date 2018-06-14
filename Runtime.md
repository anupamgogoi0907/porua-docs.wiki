# Porua Runtime
The whole ESB is developed in Java language. The core of the runtime is based on Spring. The runtime can be executed as Standalone as well as from inside the Eclipse. 

# Porua Application 
A Porua application is a simple java project created from a [maven archetype](https://github.com/anupamgogoi0907/porua-docs/wiki/Application-Development). Porua applications are configured and packaged and deployed in the Porua Runtime as a fat jar so that the runtime can process the inbound messages. A Porua application is an XML based configuration in which all the necessary connectors/components are configured. 

# Standalone Runtime
You can download the runtime from [here](https://rawgit.com/anupamgogoi0907/porua-docs/porua-artifacts/porua-esb-1.0.0-bin.zip).
The runtime structure is simple as explained below. ![](https://github.com/anupamgogoi0907/porua-docs/blob/master/images/standalone-esb.png?raw=true).

| Directory  | Description |
| ------------- | ------------- |
| app  | All the deployable jars go to this directory.  |
| lib  | Runtime specific jars.   |
| plugin  | When a custom connector is developed the palette jar must be put under this directory. Eclipse will look for this directory to load the palette components to visually display.  |
| pam | It contains the [PAM](https://github.com/anupamgogoi0907/porua-docs/wiki/Porua-Application-Manager#introduction) module.  |


# Running the Standalone Runtime
Make sure that the port 8855 is free in the machine.
Execute the following command to run,
```
sh run-esb.sh
```