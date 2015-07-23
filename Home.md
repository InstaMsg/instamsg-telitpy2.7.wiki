# InstaMsg instamsg-telitpy2.7 Client

###  Description
This is a reference guide of InstaMsg IoT messaging cloud service for instamsg-telitpy2.7.

## API
[InstaMsg](https://github.com/InstaMsg/instamsg-telitpy2.7/wiki/InstaMsg)<br>
[Message](https://github.com/InstaMsg/instamsg-telitpy2.7/wiki/Message)<br>
[Result](https://github.com/InstaMsg/instamsg-telitpy2.7/wiki/Result)<br>
[Exceptions](https://github.com/InstaMsg/instamsg-telitpy2.7/wiki/Exceptions)<br>
***

## Quick Start Guide

###   Create an InstaMsg account & get API Keys

[create an Instamsg account](https://platform.instamsg.io/signup) and [follow these steps to get](http://instamsg.io/docs/quick-start) your  _`client_id`_ & _`client_auth_token`_ .


###  Import Instamsg Client library
download it from [here](https://instamsg.io/client/python) and import it in your project <br/> 
`import instamsg`
### Get a new Instamsg instance
````javascript
var instaMsg = instamsg.InstaMsg(client_id,client_auth_token,
connectHandler,disConnectHandler, oneToOneMessageHandler,options)
                           
````
where `connectHandler` is callback for connection <br/>
       `disConnectHandler` is callback for disconnection <br/>
       `oneToOneMessageHandler` is handler for messages published to <client_id> topic <br/>
      `options` is a hash which can contain:<br/>
       _enableSocket_ = true, if Web-Socket is enabled default false <br/>
       _enableSsl_ =    true, if ssl is enabled default true <br/>
       _keepAliveTimer_ = 1000,  time to keep request alive in milliseconds. 

 **instaMsg.close() :** to close instamsg connection.
### Subscribe to a topic

````javascript
instaMsg.subscribe(topic,qos,msgHandler,resultHandler,timeout)
````
`msgHandler` is a callback, when InstaMsg client will receive a message on this _topic_ this `msgHandler` will call with message passed as parameter. <br/>
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### Unsubscribe from a topic
````javascript
instaMsg.unsubscribe(topic,resultHandler)
````
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### Publish to a topic
````javascript
instaMsg.publish(topic,message,qos,dup,resultHandler,timeout)
````
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### OneToOne Message to a client
````javascript
instaMsg.send(topic,message,qos,replyHandler,resultHandler,timeout)
````
`replyHandler` is a callback for message reply, it will call when reply of message is received with message  passed as parameter. <br/>
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

***
## Result
`resultHandler` will return result object, result object contains 4 methods.<br/>
* **result.failed() :**   return true if request not successfully completed. <br/>
* **result.cause()  :**     return cause of failure. <br/>
* **result.succeeded() :**  return true if request successfully completed. <br/>
* **result.result() :**     return result of request. <br/>