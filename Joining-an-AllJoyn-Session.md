After connecting to the bus, an AllJoyn session can be connected to using 

```javascript
bus.joinSession(success, error, service)
```

####success
The first parameter is the success callback.  It receives the session object as a parameter.  The session may be stored for use outside the callback.

```javascript
function(session) {
  // do something with the session
}
```

#### error 
The second parameter is the failure callback.  It receives the status as a parameter. 

```javascript
function(status) {
  // do something about the error
}
```

#### service
The third parameter is the service object.  A service object contains two properties: the service `name` and the `port` on which the session will take place: 

```javascript
var service = {
  name: "name.of.the.service",
  port: 12
};
```
The `name` and `port` values should match those passed to the `startAdvertisingName` method. 
