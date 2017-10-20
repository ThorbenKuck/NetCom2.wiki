If you want, you can create multiple <b>connections</b> per Client. A Connection is a communication-chanel.

Any Connection has to be established <strong>AFTER</strong> the ClientStart/ServerStart is launched! This is important, because the DefaultConnection should exist at the Point where you want to create the new Connection.

## Default

By default, NetCom2 uses the DefaultConnection. The DefaultConnection uses Sockets, to create a Communication between ClientStart and ServerStart. Please note, that using multiple Sockets per client is expensive.

------

## A Connection

A connection consits of 3 parts: a SendingService, a ReceivingService and a Key

 - The Key is nessecary to identify the connection, so it can be used. It is a class object, because i want to ensure, it can be send over the network.
 - The SendingService is responsible for writing objects to the target of the connection.
 - The ReceivingService is reponsible for receivin object from the target of the connection.

The process of establishing a new Connection requires the following Objects:
 - NewConnectionRequest
 - NewConnectionInitializer

If you want to establish a new connection between ServerStart and ClientStart, you can establish it at the Clientside or the Serverside. Establishing a new Connection is a chain of Requests and Responses between the ClientStart and ServerStart. If you establish a connection at the client side, the first action is sending a NewConnectionRequest.class to the server side. This is the only difference between client and server side connection establishment. The Server echos this Request back to the Client, and marks this connection as to be prepared. Than, the client establishes the new connection under a given key. In the traditional sense, it establishes the socket connection. Please note, that at the ServerSide, a new client is going to be created!

The second thing is, that the ClientStart and the ServerStart start a Handshake over the new connection. The Handshake is started at the serverside. The client is on hold, while the handshake is not complete. With the receiving of the Ping, the client receives a Identifier. If the DefaultConnection is already established, this key is marked as false and the client continues.

The third and last thing is the sending of a NewConnectionInitializer over the newly created connection, starting at the clientside. This initilizer contains the false id of the clientside. The serverside than merges those clients and sets the connections. After that, it releases all threads, waiting for the new connection amd echos the initializer back to the clientside. After receiving this callback, the client also releases all waiting threads.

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