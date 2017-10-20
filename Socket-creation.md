# Socket creation

If you need an custom Socket, you may change the Socket that is created upon the establishment of an Connection.

The only requirement is, that, whatever you want to use in the back end is inherited by the java Socket (on the Client side) or by the java ServerSocket (on the Server side).

To provide an custom Socket to be used inside of NetCom2, you would have to provide an implementation of the `SocketFactory` or `ServerSocketFactory` to the ClientStart or an Client inside the ServerStart.

## SocketFactory

The SocketFactory is an functional interface, which takes an port (int value) and an address (String) and turns them into an Socket or any implementation of the Socket

## ServerSocketFactory

The term "ServerSocketFactory" describes a certain Factory, which is an functional interface. It takes the port (int value) which the ServerSocket should use and turns it into an ServerSocket or any implementation of the ServerSocket.

## `SSLSocket`

If you want, you can create an custom SSLSocket, to encrypt the Communication between the ClientStart and ServerStart.

For that, you need an `ServerSocketFactory` and an `SocketFactory`. 

**Please note, that for the following example, you would have to configure the local key store!**

Let's take a look:

### ServerStart
```java
ServerStart serverStart = ...
Factory<Integer, ServerSocket> serverSocketFactory = port -> (SSLServerSocket) SSLServerSocketFactory
                        .getDefault()
                        .createServerSocket(port);

serverStart.setServerSocketFactory(serverSocketFactory);

...

try {
    serverStart.launch();
    serverStart.acceptAllNextClients();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

or in 1 line:

```java
ServerStart serverStart = ...

serverStart.setServerSocketFactory(port -> (SSLServerSocket) SSLServerSocketFactory
                        .getDefault()
                        .createServerSocket(port));

...

try {
    serverStart.launch();
    serverStart.acceptAllNextClients();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```


### ClientStart
```java
ClientStart clientStart = ...
SocketFactory socketFactory = (port, address) -> (SSLSocket) SSLSocketFactory.getDefault()
                        .createSocket(address, port);

clientStart.setSocketFactory(socketFactory);

...

try {
    clientStart.launch();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

and again in one line:

```java
ClientStart clientStart = ...

clientStart.setSocketFactory((port, address) -> (SSLSocket) SSLSocketFactory.getDefault()
                        .createSocket(address, port));

...

try {
    clientStart.launch();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

### Conclusion

With an correctly configured key store at the ClientStart- and ServerStart-side, you should now have an (with SSL) encrypted Connection. Every following Connection is then also SSL encrypted. So if you create a new Connection like this:

``` java
ClientStart clientStart = ...

clientStart.setSocketFactory((port, address) -> (SSLSocket) SSLSocketFactory.getDefault()
                        .createSocket(address, port));

...

try {
    clientStart.launch();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}

try {
    clientStart.createNewConnection(TestConnection.class).synchronize();
} catch(InterruptedException e) {
    e.printStackTrace();
}

clientStart.send(new TestObject(), TestConnection.class);
```

The now send TestObject over the TestConnection is SSL encrypted.    
This works for the ServerStart respectively!

## Considerations

### ServerStart

Whilst you can change the ServerSocket, you can not change the internally used Socket. If you worked with a ServerSocket beforehand, you know this snipped:5678

```java
ServerSocket serverSocket = ...
Socket clientSocket = serverSocket.accept();
```

This is important, because NetCom2 uses its own Asynchronization mechanisms to ensure asynchronous behavior. It does not use the java.nio package.

Also, likewise to the ClientStart, you should set the ServerSocketFactory as soon as possible, but at least before calling `ServerStart#launch`. For example like this:

```java
ServerStart serverStart = ServerStart.at(/* ... */);

serverStart.setServerSocketFactory(port -> {});

// Do something else with the serverStart
...

try {
    serverStart.launch();
    serverStart.acceptAllNextClients();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

But this is also legal:


```java
ServerStart serverStart = ServerStart.at(/* ... */);

// Do something else with the serverStart
...

serverStart.setServerSocketFactory(port -> {});

try {
    serverStart.launch();
    serverStart.acceptAllNextClients();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

So at this point in time, it is just a "best practice" to provide the ServerSocketFactory as soon as possible.

### ClientStart

On the ClientStart, the SocketFactory should be provided as soon as possible, but at least before calling `ClientStart#launch`. For example like this:

```java
ClientStart clientStart = ClientStart.at(/* ... */);

clientStart.setSocketFactory((port, address) -> {});

// Do something else with the clientStart
...

try {
    clientStart.launch();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

It is legal to state everything in reverse like this:

```java
ClientStart clientStart = ClientStart.at(/* ... */);

// Do something else with the clientStart
...

clientStart.setSocketFactory((port, address) -> {});

try {
    clientStart.launch();
} catch(NetComException e) {
    e.printStackTrace();
    System.exit(1);
}
```

Note however, that what ever you do before the `setSocketFactory` part might need a Socket. By default, NetCom2 does not need any Communication within the setup of an ClientStart.

So at this point in time, it is just a "best practice" to provide the SocketFactory as soon as possible.