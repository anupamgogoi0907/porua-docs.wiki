# Introduction 
Porua Application Manager (PAM) is a web module to facilitate management of Porua Applications. The module comes bundled with the Porua Standalone ESB.

# Run the PAM
PAM requires the [Standalone ESB](https://github.com/anupamgogoi0907/porua-docs/wiki/Runtime#porua-runtime) up and running. (Because internally it connects to the Standalone ESB via JMX)

## Starting the Standalone PAM 

Run the following script to run the ESB
```
sh run-esb.sh
```
Once the ESB is up and running start the PAM module,
```
sh run-pam.sh
```
# Using PAM
Navigate to http://localhost:8080/ and you will be presented with a very simple interface,

![UI](https://github.com/anupamgogoi0907/porua-docs/blob/master/images/pam/login.png?raw=true)
Use the following credentials,
```
login: admin
password: admin
```
