# Introduction

Some basic components are provided in the module. The source code can be found [here.](https://github.com/anupamgogoi0907/porua-connectors/tree/master/porua-components)

# Usage
To use this module the following dependency must be provided to the [project](https://github.com/anupamgogoi0907/porua-docs/wiki/Configuration).
```
<dependency>
   <groupId>com.porua</groupId>
   <artifactId>porua-components</artifactId>
   <version>1.0.0</version>
</dependency>
```
Note that the ESB is not providing any connector/component itself. So, you need to inject the dependencies manually to the application project.

# Payload Setter

The payload can be set manually using this component.
<p align="left">
<img height="600" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/set-payload.png?raw=true" />
</p>

| Field        | Description|
| ------------- |:-------------:| 
| file      | File path to load payload | 
| payload      | The payload string      |

Note: **file**  input gets priority if both are present.

## Porua Expression 
**payload** field accepts Porua Expression Language (PEL).
For example, 
```
mapVariable['access_token']
```
To know more about it, please read [Porua Expression Language](https://github.com/anupamgogoi0907/porua-docs/wiki/Porua-Expression-Language).

# Variable Setter

It can be used to set variable.
<p align="left">
<img height="600" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/set-variable.png?raw=true" />
</p

| Field        | Description|
| ------------- |:-------------:| 
| name      | Name of the variable | 
| value      | value of the variable     |

## Porua Expression 
**value** field accepts Porua Expression Language (PEL).
For example, 
```
mapVariable['access_token']
```
To know more about it, please read [Porua Expression Language](https://github.com/anupamgogoi0907/porua-docs/wiki/Porua-Expression-Language).

# Logger

It simply logs the payload of the application.The log level is **info**.

<p align="left">
<img height="400" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/logger.png?raw=true" />
</p

_Improvement: Instead of the payload it should accept any value to be logged and also the log level should be user choosable._


# JSON To Java

It simply converts JSON payload to java objects (map).

<p align="left">
<img height="400" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/json-to-java.png?raw=true" />
</p

_Improvement: Instead of the payload it should accept any value to be transformed._

# JSON To XML

It simply converts JSON payload to XML.

<p align="left">
<img height="400" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/json-to-xml.png?raw=true" />
</p

_Improvement: Instead of the payload it should accept any value to be transformed._

# Java Component

You can extend the logic using the Java Component. Here is a simple screenshot,
<p align="left">
<img height="400" width="500" src="https://github.com/anupamgogoi0907/porua-docs/blob/master/images/basic/java-comp.png?raw=true" />
</p

Field description,

| Field        | Description|
| ------------- |:-------------:| 
| className      | The class implementing the Pluggable interface. | 

To write your own logic, create a class that extends the Pluggable interface. Here is a demo snippet.
```
@Override
public void onCall(ApplicationContext springCtx, PoruaContext poruaCtx, Object payload) {
		InputStream is = (InputStream) payload;
		DocumentContext ctx = JsonPath.parse(is);
		Object res = ctx.read("$.data[0]");

		// Set the payload to the extracted data.
		poruaCtx.setPayload(res);
	}

```
Description of the method parameters,

| Parameter        | Description|
| ------------- |:-------------:| 
| ApplicationContext      | The Spring context of the application | 
| PoruaContext      | It contains the declared variables, Http headers, parameters etc |
| Object      | This is a copy of the actual payload. If you need to modify the payload make changes on it and then set the payload of the application in the PoruaContext.setPayload(value) |