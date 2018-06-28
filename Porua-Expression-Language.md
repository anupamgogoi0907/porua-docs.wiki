# Introduction

Basic support for an expression language has been added to the initial version. The expression language processor is backed by Spring Expression Language. 

# Reserved Keywords

| Keyword        | Description           | 
| ------------- |:-------------:| 
| mapVariable      | It's a java map and holds all the variables declared in the application. | 
| mapHeader      |  It's a java map and holds all the headers received in a request. | 
| mapParam      |  It's a java map and holds all the parameters received in a request. | 
| payload      |  The payload of the application. | 

# Expression

The runtime supports Porua Expression as well as [JSON expression.](https://github.com/json-path/JsonPath)
An expression must not be enclosed with **"**. The following is a wrong expression,
**"mapVariable['access_token']"** or **'mapVariable['access_token']'**


# Examples

* Extract the value of a variable called **access_token**
```
mapVariable['access_token']
```
* All expression operating on a JSON payload should start with prefix **json:**. For example,
```
json:($.access_token,payload)
```
This expression will extract the field  **access_token** from the JSON payload from its root. To learn more JSON path please read [this.](https://github.com/json-path/JsonPath) 

* String literals must be single quoted.
E.g 'Hello World' valid while "Hello World" is invalid.


