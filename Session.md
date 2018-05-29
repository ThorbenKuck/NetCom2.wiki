# The Session
## What is a Session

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

## Accessing the Session
The Session can be accessed by several means. The most common way of accessing it, is via the CommunicationRegistration. You can get the Session of the current Client in the following fashion:
```java
ServerStart serverStart = ...
CommunicationRegistration registration = serverStart.getCommunicationRegistration();
registration.register(TestObject.class).addFirst((session, testObject) -> ...);
```
If you choose 2 attributes, the second will be the session for the current ClientStart.

Further you can iterate over all clients in <code>ServerStart.getClientList()</code> or provide an ClientConnectedHandler and access the Session via <code>Client.getSession()</code>.

------

## Mechanims

The Session provides multiple functionalitys. Those are:

* <b>Events</b><br>Which are detailed at the next Section.
* <b>Properties</b><br>Each Session has an private set of Properties, which can be freely manipulated. You can access the Properties by stating <code>Session.getProperties();</code>. If you want, you can set a custom Properties-Object by stating <code>Session.setProperties(Properties);</code>. You do not need to provide certain Properties.
* <b>Identification</b><br>A Session can be Identified. You set the value by stating <code>Session.setIdentified(boolean);</code> and read it by stating <code>Session.isIdentified();</code>. By Default this Value does nothing in particular, but you can use it, to secure your server using a login-system or something.<br>Further an Session has an unique identifier. ~This is set at the creation of the Session and it is not recommendet to override this identifier.~ This Identifier is outdated. You may set it freely. Again, like the identified flag, this does nothing in particular
* <b>send</b><br>By stating <code>Session.send(Object)</code> you can offer an Object to be send over the Network. It will be send over the DefaultConnection to the ClientStart which send the object you received.