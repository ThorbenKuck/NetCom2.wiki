Blocking communication with NetCom2 is basically an reactive style of waiting on and releasing Threads. 

## Build in Blocking-Mechanisms

Let's take a look at an non-blocking example of sending something from the Client to the Server:

```java
private void send() {
    clientStart.send().objectToServer(new TestObject());
    importantWorkDependingOnSendTestObject();
}
```

This will return almost imediatly and the next method <code>importantWorkDependingOnSendTestObject();</code> will most likely not be able to tell, wehter the TestObject has been send or not. We can synchronize this, by utilizing the return-value of this Method

```java
private void send() {
    ReceiveOrSendSynchronization synch = clientStart.send().objectToServer(new TestObject());
    synch.andWaitForSendFinished();
    importantWorkDependingOnSendTestObject();
}
```

This class utilizes the <code>ListenAndExpect</code> interface, which will latch onto the SendingService and ReceivingService and wait for the finish of the corresponding call. So, if we wanted to wait for the Receiving of any Object, before going on, we could call

```java
private void send() {
    ReceiveOrSendSynchronization synch = clientStart.send().objectToServer(new TestObject());
    synch.andWaitForReceiving(TestObjectTwo.class);
    importantWorkDependingOnSendTestObject();
}
```

Now we can assure, that the TestObjectTwo has been received AND handled.

## Sneak Peak, Connections

Creating a Connection also is an asynchronous task. The Client defines the starting-point of this task. It works like this:

```java
private void newConnection(Class<?> key) {
    client.createNewConnection(key);
    sendObjectToServer(new TestObject(), key);
}
```

This snipped might suggest that the method <code>sendObjectToServer</code> now will send an TestObject over the new Connection <code>key</code>. The reallity however is quit different. The Connection-Establishment takes quit a while. It provides an Mechanism to ensure the Connection is established right as you need it.

```java
private void newConnection(Class<?> key) {
    Awaiting awaiting = client.createNewConnection(key);
    sendOnDefaultConnection(new TestObject());
    awaiting.synchronize();
    sendOnNewConnection(new TestObject(), key);
}
```

------

## Custom Synchronization methods

If you want you code to look like this (let's get real, who wants that anyways?), you can use the provided Synchronization-Methods.

### Awaiting

Using the Awaiting interface is extremly easy.

```java
class AsynchExample {
    private ExecutorService threadPool;

    // ...

    public Awaiting someAsynchTask() {
        Synchronize synchronize = new DefaultSynchronize();
        threadPool.submit(() -> importantTask(synchronize));
        return synchronize
    }

    private void importantTast(Synchronize synchronize) {
        // Really important and Asynch work!
        synchronize.goOn();
    }
}
```

So you could do the Following:

```java
new AsynchExample().someAsynchTask().synchronize();
```

What is the advantage over Thread.join();?

Well, first of all, you do not have to know the Thread, secondly you can pass it right where you need it and thirdly you can Reset and therefor reuse this Synchronize instance.

Further more you can create an SynchronizeNullObject by doing either of those opperations:

```java
Synchronize synchronize;

synchronize = Synchronize.empty();
synchronize = new EmptySynchronize();
```

Also provided is an AbstractSynchronize, which uses the <code>java.util.concurrent.CountDownLatch</code>.