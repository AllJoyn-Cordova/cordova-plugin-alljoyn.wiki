### Proxy Objects vs. Application Objects

In a nutshell, an Application Object is a local AllJoyn object, while a Proxy Object is the proxy for some remote application's Application Object. For example, if an app is going to control an AllJoyn enabled TV (as a remote), it will use a Proxy Object which implements the relevant TV AllJoyn interfaces. Whereas the AllJoyn enabled TV's embedded app will implement those same interfaces through an Application Object.

### AllJoyn Objects
An AllJoyn Object (Proxy Object or Application Object) is defined by two properties; its path and the interfaces it implements. 

```javascript
var aProxyObject = {
  path: ‘/path/to/object’, 
  interfaces: [
    InterfaceArray1, 
    InterfaceArray2, 
    null
  ]
}
```

The path is a string of the form `'/a/b'` which should be unique within the app.  `interfaces` is a null-terminated array of [interface arrays](https://github.com/SNASW/Web-Psychic-MeshPj-Tools/wiki#defining-an-interface).

e.g.

```javascript
var chatServiceObject = {
  path: "/chatService",
  interfaces: [
    [
      "org.alljoyn.bus.samples.chat",
      "!Chat str>s",
      null
    ],
    null
  ]
}
```

### Registering Objects
The AllJoyn.registerObjects method signature is defined as follows:

```javascript
registerObjects: function(success, error, applicationObjects, proxyObjects)
```

Usage:

```javascript
AllJoyn.registerObjects(
  function(){console.log('Success!');}, 
  function(){console.log('Failure!');}, 
 applicationObjects, 
  proxyObjects
);
```
`applicationObjects` and `proxyObjects` are null-terminated arrays of Alljoyn objects.  
        
After registering successfully, the objects can be used via the calls to send signals, call methods, and add listeners.
