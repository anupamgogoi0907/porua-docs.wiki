# Introduction

Basic support for an expression language has been added to the initial version. The expression language processor is backed by Spring Expression Language. 

# Reserved Keywords

| Keyword        | Description           | 
| ------------- |:-------------:| 
| mapVariable      | It's a java map and holds all the variables declared in the application. | 
| mapHeader      |  It's a java map and holds all the headers received in a request. | 
| mapParameter      |  It's a java map and holds all the parameters received in a request. | 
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
In the expression json:(arg1,arg2), the first argument is the JSON path and the second argument is the JSON data. In our example, our JSON data is in the payload. It can be anything e.g  

```
json:($.access_token,mapVariable['jsondata'])
``` 

is valid if we have assigned some valid JSON string (or InputStream) to the jsondata variable.

This expression will extract the field  **access_token** from the JSON payload from its root. To learn more on JSON path please read [this.](https://github.com/json-path/JsonPath) 

* String literals must be single quoted.
E.g 'Hello World' valid while "Hello World" is invalid.


