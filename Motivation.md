## Introduction

If you are using over-network-communications in your project, you know what they look like.
Maybe you use Netty or any other framework, that provide a basic (or advanced) Client-Server communication. Those frameworks mostly support a massive amount of functionality but lack in one part: accessibility.

## Basic Communication

If you break it down, a Client-Server-Project really is a Client, asking a Server for any logic-result. Like MVP, this is a decoupled process. The Client doesn't really know, what the Server uses, or how he handles any Request, but it knows, that there is a Server that computes requests. And most of the time, a response comes back. It only knows where to send the request and how to handle the response

This is the core-idea of NetCom2. The Server and Client define, how they react to certain Objects (clustered by classes) and do something with them. The heart of this is the CommunicationRegistration. Take this snipped for example:

```java
serverStart.getCommunicationRegistration()
           .register(TestObject.class)
           .addFirst(System.out::println);
```

This snipped clearly states, that the ServerStart will, if a TestObject arrives, simply print it out. It does not know how it arrives or when, but if it does, it can handle it. If we would translate this snipped to a case, where it does not go over the network, but using the `google.guava.EventBus`, it would look something like this:

```java
@Subscribe
public void handleTestObject(TestObject testObject) {
    System.out.println(testObject);
}
```

We await any TestObject and print it out.
If we wanted to trigger this, we would do this at NetCom2:

```java
clientStart.send()
           .objectToServer(new TestObject());
```

And again, translated to the `google.guava.EventBus`:

```java
eventBus.post(new TestObject());
```

On Both snippets you don't really know, where it will land, it will just land anywhere and it will be handled.

But DeadEvents are a real concern. Let's take a look on how to handle a DeadEvent at NetCom2

```java
serverStart.getCommunicationRegistration()
           .addDefaultCommunicationHandler(object -> {/* Do something, print it or anything. */});
```

And again, the same code at the google.guava.EventBus:

```java
@Subscribe
public void handleDeadEvent(DeadEvent deadEven) {
    // Do something, print it or anything.
}
```
#### Alternatives

If you want to, you can use NetCom2 in a real EventBus-fashion. Note however, that this little detail has its side effects!

You can write Objecthandler in an EventBus-Style like this:

```java
class AObject {
    ...

    @ReceiveHandler
    public void handleTestObject(TestObject testObject) {
        // do something with the TestObject
    }
}

class Main {
    
    private AObject aObject;

    ....

    public void register() {
        clientStart.getCommunicationRegistration()
                   .register(TestObject.class)
                   .to(aObject);
    }
}
```

This will, like the google.guava.EventBus detect the Method <code>AObject#handleTestObject</code> and inject its dependencies. If you need the Session, or the Connection, you can also write something like this:

```java
class AObject {
    ...
    public void handleTestObject(Session session, TestObject testObject) {
        // do something with the TestObject and the Session.
    }
}
```

or

```java
class AObject {
    ...
    public void handleTestObject(Connection connection, Session session, TestObject testObject) {
        // do something with the TestObject, the Session and the Connection.
    }
}
```

you can arrange this in any order you like. However, the side effects are a very limited ReceivePipeline access, because this might seal the pipeline! Take a look at the ReceivePipelinePolicy!

Even further, this uses Reflections (buuuh), which means, that this is very work intensive! So keep this in mind, if you use the to method!

### Other Problems

Both snippets are (maybe only in a sense) reactive. If an TestObject arrives, we will print it and if we receive anything, that we don't know, we will "Do something, [...]". But building a Client-Server-Communication framework comes with more problems. This is the reason, why it is highly modular. By default it uses the java serialization. But maybe, this is not for you because it is not fast enough/not suitable/simply to static. You are not bound to it. You can change it, by saying:

```java

// Client-Side
clientStart.setMainSerializationAdapter(/* Your serializationAdapter goes here */);
clientStart.setMainDeSerializationAdapter(/* Your deSerializationAdapter goes here */);

// Server-Side
serverStart.addClientConnectedHandler(client -> {
    client.setMainSerializationAdapter(/* Your serializationAdapter goes here */);
    client.setMainDeSerializationAdapter(/* Your serializationAdapter goes here */);
});

```

But what if you don't want to use the Java-Serialization for everything, but for most things. You can use the fallbackSerialzation, which are searched, if the mainSerialization fails. This would look something like this:

```java
// Client-Side
clientStart.addFallBackSerialization(/* You fallbackSerializationAdapter goes here */);

// Server-Side
serverStart.addClientConnectedHandle(client -> {
    client.addFallBackSerialization(/* You fallbackSerializationAdapter goes here */);
});
```

So if we wanted to, we yould write a FallBackSerializationAdapter only for our TestObject, which turns it into a string and a FallBackDeSerializationAdapter, which turns it back into an real Object.

Like the Serialization-Process, you can change nearly every little Detail, like (for example):
<ul>
<li>Logging: The output of NetCom2<br />
<code>NetComLogging.setLogging(/* An implementaion of the Logging-interface */);</code></li>
<li>Encryption: The encryption of the Strings, that are send over the Network<br />
<code>client.setEncryptionAdapter(/* An implementation of the EncryptionAdapter-interface */);</code></li>
<li>ConnectionHandling: What to do, if a Client connects<br />
<code>serverStart.addClientConnectedHandler(/* An implementaion of the ClientConnectedHandler-interface */);</code></li>
<li>DisconnectedHandling: What to do, if a Client disconnects<br />
<code>client.setDiconnectedHandler(/* An implementation of the DisconnectionHandler */);</code></li>
<li>[Server]SocketFactory: The Factory, that will create the underlying Socket<br />
<code>serverStart.setServerSocketFactory(/* An implementation of the Factory<Integer, ServerSocket>-interface */);</code>
</ul>

All of those (except the Logging-interface) are FunctionalInterface, so that you can use Lambdas and Method-References.