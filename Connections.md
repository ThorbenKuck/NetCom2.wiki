If you want, you can create multiple <b>connections</b> per Client. A Connection is a communication-chanel.

Any Connection has to be established <strong>AFTER</strong> the ClientStart/ServerStart is launched! This is important, because the DefaultConnection should exist at the Point where you want to create the new Connection.

## Default

By default, NetCom2 uses the DefaultConnection. The DefaultConnection is a Class, that identifies the Connection, as an Connection, that is established at the point the ClientStart and the ServerStart initially connect. Please note, that using multiple Sockets per client is expensive.

------

## A Connection

A connection is an interface, which represents a Socket-connection. Connections by default can be either TCP, UDP and NIO.

**Before diving into the different existing Connection-Types, let me state, that the UDP-Connection is currently in an experimental state. This should not be used by now, especially at the Server side!**

The TCP Connection 

------

## Initializing a new connection from the clientside

Initializing a new Connection from the clientside is easy. The ClientStart wrapps the newConnection method to encapsulate the Client. So just do the following:

```java
ClientStart clientStart = ClientStart.at(4444)
clientStart.launch();
//Returns a synchronization mechanism, to await the creation of the Connection
Awaitin awaitin = clientStart.newConnection(TestObject.class);
// with this call, the current thread waits, until the connection is completed.
//It throws a InterruptedException, if an error happens.
awaitin.synchronize();
//sending over the new connection
//Note that the Object alone has no effect, over which connection ist is going to be send!
ClientStart.send().objectToServer(new TestObject(), TestObject.class);
```

## Initializing a new Connection from the serverside:

This is a bit more tricky, than you might think! A new Connection has to be initialized using the Client-interface like this:

```java
// This snipped is related to the ServerStart!
// It is inside of an Communication or whatever
Client client = ...
Class<?> key = ...

Awaiting awaiting = client.createNewConnection(key);
awaiting.synchronize();
```

HOWEVER! Do NOT, and i repeat NOT do this in the ClientConnectedHandler! The Connection-Creation mechanism starts with the creation of an new Socket! This means, that if you do the Connection establishment inside of an ClientConnectedHandler, you will have an inifinit recursion until you have no free ports! Use one of the following types:

### With custom User-Objects

This is my recommandation, since you now also have a custom representation of the user.

```java
class User {
    // Some important attributes and methods
}

public class Example {
    private Mapping<User, Client> userClientMapping = new ClientMapping<>();

    public void newConnection(User u, Class<?> key) {
        userClientMapping.get(u).ifPresent(client -> client.createNewConnection(key).synchronize());
    }
}
```

### With the internal ClientList

Alternatively you could access the clients directly through the ServerStart.clientList();

```java
public class Example {

    private ServerStart serverStart;
    private Class<?> key;

    // ...

    public void register() {
        serverStart.getCommunicationRegistration()
                   .register(TestObject.class)
                   .addFirst((session, testObject) -> serverStart.clientList()
                              .getClient(session)
                              .ifPresent(client -> client.createNewConnection(key)));
    }
}
```

### Synchronization

Just like at the ClientSide, those creations are asynchronous. The method <code>client.creatNewConnection(Class<?>);</code> will return imedatily and returns an Awaiting instance, to synchronize until the new Connection is established.