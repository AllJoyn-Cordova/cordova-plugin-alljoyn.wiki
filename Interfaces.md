### Defining an Interface:

An AllJoyn interface is represented as an array of Strings. The first entry of the array defines the interface name. Subsequent entries define the Properties, Signals, and Methods. To distinguish these three different types of entries, the plugin uses a preceding '@', '!', or '?' respectively. 

Parameters of a Method or signal are defined using the following format: The parameter name (which is optional), followed by an '<' or '>', then followed by one or more characters defining the parameter type. Using a '<' specifies the parameter as being in the in direction whereas an '>' means the parameter is in the out direction. In other words, '<' parameters are input parameters in the regular sense; whereas '>' parameters are mutable parameters used like return values. E.g.

```javascript
'?TransitionLampState Timestamp<t NewState<a{sv} TransitionPeriod<u LampResponseCode>u'
```

This code snippet defines a Method named TransitionLampState. The Method takes 4 parameters; the three input parameters TimeStamp (of type unsigned 64-bit integer), NewState (of type map of string variants), and TransitionPeriod (of type unsigned 32-bit integer), and 1 output parameter LampResponseCode (of type unsigned 32-bit integer).

In the context of Properties, using an '>' specifies a parameter as readable, using an '<' specifies a parameter as writable, and using an '=' specifies a parameter as read-writeable. E.g.
   
```javascript
'@Version >u',
'@Wattage =u'
```

This code snippet defines two Properties. A read-only Property Version, and a read-writable Property Wattage.

 An example of a full interface for reference:

```javascript
var lampStateInterface = 

  [
    'org.allseen.LSF.LampState',

    '?TransitionLampState Timestamp<t NewState<a{sv} TransitionPeriod<u LampResponseCode>u',

    '?ApplyPulseEffect FromState<a{sv} ToState<a{sv} period<u duration<u numPulses<u timestamp<t LampResponseCode>u',

    '!LampStateChanged LampID>s',

    '@Version >u',

    '@OnOff =b',

    '@Hue =u',

    '@Saturation =u',

    '@ColorTemp =u',

    '@Brightness =u',

    ''

  ];
```

### Useful Reference for Parameter Types
https://allseenalliance.org/docs/api/java/org/alljoyn/bus/annotation/Signature.html

![](https://files.slack.com/files-pri/T025M12LX-F045HF613/screen_shot_2015-03-25_at_11.14.02_am__2_.png)

###Targeting an interface's method/signal/property
Many of the plugin's methods require an `indexList` parameter which is used to identify which interface and which method/signal/property of the interface the method will target.  

`indexList` is an array with four elements, each of which is an array index.  
- Index 0: The index in registeredObjects array.  This should be `1` if targeting an interface in the applicationObjects array (passed as third parameter to `AllJoyn.registerObjects()`) or `2` if targeting an interface in the proxyObjects array (passed as fourth parameter to `AllJoyn.registerObjects()`).
- Index 1: Index of the object that contains the `interfaces` and `path` properties in the selected `registeredObject` 
- Index 2: Index of the interface we are interested in
- Index 3: 1 less than the index of the interface signature (Or, think of this as not counting the name of the interface, which is the first element in the array.)

Example: 

```javascript
        var appObjects = [{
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
```

The indexList value to refer to the notify signal would be [1, 0, 0, 0].  The indexList value to refer to the Version property would be [1, 0, 0, 1].  
