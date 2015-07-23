***
##Constructor

`InstaMsg(clientId, authKey, connectHandler, disConnectHandler, oneToOneMessageHandler, options={})`

**clientId**: Client id registered on InstaMsg cloud service.<br>
**authKey**: Authentication key of the client.<br>
**connectHandler**: Callback to be called on successful connection with InstaMsg cloud service.<br>
**disConnectHandler**: Callback to be called on successful disconnection from InstaMsg cloud service.<br>
**oneToOneMessageHandler**: Callback to be called on receiving a one to one message for client.<br>

***
##Methods

`publish(topic, msg, qos, dup, resultHandler, timeout)`

`subscribe(topic, qos, msgHandler, resultHandler, timeout)`

`unsubscribe(topics, resultHandler, timeout)`

`send(clienId, msg, qos, dup, replyHandler, timeout)`

`log(level, message) `

***