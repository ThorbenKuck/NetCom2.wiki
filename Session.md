# What is a Session

A Session is an Interface, which basically represents an Container for multiple things connected to a certain Client. Every ClientStart has an Representation as an Client, which contains such said Session. The Session is set, as the Client connects and shared throughout each Connection. Further is each Session unique. If you want, you can override the request a new Session for an Client, by calling:
```java
Client client = ...
client.setup();
```
or provide an custom Session by stating:
```java
Client client = ...
Session mySession = ...
client.setSession(mySession);
```

Both will produce an warning, when you override an existing Session.    
Further: You can't provide <code>null</code> as an Session.

------

## Mechanims

The Session provides multiple functionalitys. Thos are:

* <b>Events</b><br>Which are detailed at the next Section.
* <b>Properties</b><br>Each Session has an private set of Properties, which can be freely manipulated. You can access the Properties by stating <code>Session.getProperties();</code>. If you want, you can set a custom Properties-Object by stating <code>Session.setProperties(Properties);</code>. You do not need to provide certain Properties.
* <b>Identification</b><br>A Session can be Identified. You set the value by stating <code>Session.setIdentified(boolean);</code> and read it by stating <code>Session.isIdentified();</code>. By Default this Value does nothing in particular, but you can use it, to secure your server using a login-system or something.<br>Further an Session has an unique identifier. This is set at the creation of the Session and it is not recommendet to override this identifier.