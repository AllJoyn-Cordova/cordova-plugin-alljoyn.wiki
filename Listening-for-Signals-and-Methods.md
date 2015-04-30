After getting a reference to the AllJoyn bus, listeners can be added to AllJoyn session signals and/or methods in order to respond to a client sending that signal or calling that method.  Listening to bus signals is not covered here.

Within the AllJoyn bus definition, the method to add a listener has the following signature:

```javascript
addListener: function(indexList, responseType, listener)
```

####indexList
The indexList is the four-element integer array pointing to the application/proxy-object list, the AllJoyn object index, the interface index, and the interface method/signal index respectively ([details](https://github.com/AllJoyn-Cordova/cordova-plugin-alljoyn/wiki/Interfaces#targeting-an-interfaces-methodsignalproperty)). 

####responseType
The responseType is a string representing the signal/method type signature. In the case of a signal, this will be a concatenation of all the output types. In the case of adding a listener for a method, this will be a concatenation of all the input parameter types.

####listener
The function that will be triggered when the signal/method call is received. 

####Example:

```javascript
var applicationObjects = [
  {
    path: "/SimpleService",
    interfaces: [
      [
        "org.alljoyn.bus.samples.simple.CounterInterface",
        "?getCounter >i",
        "?setCounter <i",
        null
      ],
      null
    ]
  }
];

var proxyObjects = [{
        path: "/info",
        interfaces: [
            [
                "org.alljoyn.Notification",
                "!notify >q >i >q >s >s >ay >s >a{iv} >a{ss} >a(ss)",
                "@Version >q",
                "",
            ],
            null,
        ]

    },
    null
];

//…After connecting, registering objects, etc.

//Add signal listener for !notify >q >i >q >s >s >ay >s >a{iv} >a{ss} >a(ss)
allJoynBus.addListener([2, 0, 0, 0], "qiqssaysa{iv}a{ss}a(ss)", function(args) {
    //args.arguments[0] is of type q, args.arguments[1] is of type i, etc.
    console.log(“notification received.”);
});

//Add method listener for ?getCounter >i
allJoynBus.addListener([1, 0, 0, 0], "", function(args) {
    //args.arguments will be empty.
    console.log("decrement listener called. args = " + args);
});

//Add method listener for ?setCounter <i
allJoynBus.addListener([1, 0, 0, 1], "i", function(args) {
    //args.arguments[0] will be of type i.
    console.log("decrement listener called. args = " + args);
});
```


**Note**: As of 4/14/15 org.allseen.alljoyn plugin version 0.0.4 (`cordova plugin` on the command line to see installed plugins and their versions) does not support returning values from a called method.  This functionality has been added in the repository, so removing the plugin and installing it from github (`cordova plugin remove org.allseen.alljoyn` followed by `cordova plugin add https://github.com/AllJoyn-Cordova/cordova-plugin-alljoyn.git`) adds the `addListenerForReply` method.  This is used in much the same way as `addListener`, with two exceptions.  

First, any arguments received by the method are in the the listener function's parameter's message property

Second, the listener function's parameter has `replySuccess` and `replyFailure` methods which can be used both to trigger the calling method's success or failure callback and to send arguments back to the calling method.

The following example adds a listener which returns a random number: 
```javascript
    var randomIndexList = [1, 0, 0, 3]; // '?random random>i'
    var randomListener = function(msgForReply) {
        //received arguments are bundled in msgForReply.message
        console.log("random method called!");
        msgForReply.replySuccess('i', [Math.floor((Math.random() * 10) + 1)]);
    };
    alljoynBus.addListenerForReply(randomIndexList, '', randomListener);
```