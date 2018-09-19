NetCom2 uses non-blocking communication by default. This means that you cannot influence the order of execution. So take this little snipped for example:

```java
package example;

class ClientTest implements Runnable {
    private ClientStart clientStart;
    
    @Override
    public void run() throws Exception {
        clientStart = ClientStart.at("localhost", 4444);

        clientStart.launch();

        Sender sender = Sender.open(clientStart);

        sender.objectToServer(new TestObject());
        sender.objectToServer(new TestObjectTwo());
        sender.objectToServer(new TestObjectThree());
        sender.objectToServer(new TestObjectFour());
    }
}

class ServerStart {
    private ServerStart serverStart;
    
    @Override
    public void run() throws Exception {
        serverStart = ServerStart.at(4444);
        serverStart.getCommunicationRegistration()
                        .addDefaultCommunicationHandler(o -> System.out.println(o.getClass().getSimpleName()));

        serverStart.launch();
        serverStart.acceptAllNextClients();
    }
}
```

You would expect the following output:

TestObject    
TestObjectTwo    
TestObjectThree    
TestObjectFour

However, it can appear in any possible combination. This has to do with 2 factors:    
1. The CommunicationRegistration is handling every communication asynchronously
2. The Network may delay the receiving of any of those Objects.

But even if you receive all at the same time, because they are run in separate Threads, you cannot ask to perform those at any specific order (except if you implement an system to handle those of course).

Now, it goes deeper. If you take a look again at the sending-part of this example:

```java
sender.objectToServer(new TestObject());
sender.objectToServer(new TestObjectTwo());
sender.objectToServer(new TestObjectThree());
sender.objectToServer(new TestObjectFour());
```

the objectToServer method is exitet imediatly, this method does not wait until the Object is actualy written to the Connection, it (from your point of view) is just returning. To be precise, the Sender passes the Object to the Client, which extracts the sending into another Threads.