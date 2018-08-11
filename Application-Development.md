# Introduction
Developing Porua Application is as easy as developing any other Drag & Drop application. The provided eclipse plugin comes with few built-in components. They can be dragged and dropped to the Porua application editor and configured. 

### Important Note
The initial version contains very few components. But, the beauty of the platform is that the platform comes with custom component development toolkit and thereby components can be developed and added to the runtime. For more information please read the [Connector Development section](https://github.com/anupamgogoi0907/porua-docs/wiki/Connector-Development-Guide)

# Application Development Guide
Before starting application development please install Maven and [configure](https://github.com/anupamgogoi0907/porua-docs/wiki/Configuration). Also please read about the [Eclipse plugin](https://github.com/anupamgogoi0907/porua-docs/wiki/Eclipse-Plugin)

## Create Porua Application
Use the following archetype to create a Porua Application,
```
mvn -B archetype:generate \
    -DarchetypeGroupId=com.porua \
    -DarchetypeArtifactId=archetype-porua-archetype \
    -DarchetypeVersion=1.0.0  \
    -DgroupId=com.dev.app \
    -DartifactId=my-app
```
Once the project is created browse to the root folder of the project and execute the following Maven commands,

```
mvn compile
mvn eclipse:eclipse
```

## Import the project 
Import the project to Eclipse. The project structure is as shown below,
![Project Structure](https://github.com/anupamgogoi0907/porua-docs/blob/master/images/project-structure.png?raw=true)

It's a simple Maven project. New configuration files can be added by right-clicking on the root of the project and New -> Porua Wizards -> Configuration File. Components can be added by dragging from the Palettes view and dropping to the configuration file. 

## Running the Project
Running the project is still manual. A simple piece of Java code should be written to run the project. (In the coming version this feature will be implemented in the Plugin itself)

```
package runner;

import com.porua.container.PoruaContainer;

public class AppRunner {

	public static void main(String[] a) throws Exception {
		 PoruaContainer.scanSingleApp();
	}

}

```

Build the project first using Maven

```
mvn clean install

```
After this step, execute the Java class method. The app will be up and running.

# To Do
Debugging functionality is not yet implemented in the current version of the plugin. In the next version it will be implemented.