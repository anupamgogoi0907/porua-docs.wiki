# Introduction

Basic support for an expression language has been added to the initial version. The expression language processor is backed by Spring Expression Language. 

# Reserved Keywords

| Keyword        | Description           | 
| ------------- |:-------------:| 
| mapVariable      | It's a java map and holds all the variables declared in the application. | 
| mapHeader      |  It's a java map and holds all the headers received in a request. | 
| mapParam      |  It's a java map and holds all the parameters received in a request. | 
| payload      |  The payload of the application. | 