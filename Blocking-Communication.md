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

The Awaiting interface is extremely easy to use.

```java
class AsynchExample {
    private ExecutorService threadPool;

    // ...

    public Awaiting someAsynchTask() {
        Synchronize synchronize = new DefaultSynchronize();
        threadPool.submit(() -> importantTask(synchronize));
        return synchronize
    }

    private void importantTask(Synchronize synchronize) {
        // Really important and Asynch work!
        synchronize.goOn();
    }
}
```

Because the `Synchronize` class is of the type Awaiting, you can use the Synchronize instance internally and give an Awaiting instance back to the waiting process. This gives the internal process the power over the waiting Threads and the waiting processes the power to wait for the release of this Awaiting.

By stating `synchronize.goOn();`, you unleash all threads waiting for the completion (or, in other words, all Threads that called `Awaiting#synchronize`).

Also, if you want, you can reuse the Synchronize by stating `Synchronize#reset` and notify about some error that happened within the calculation by stating `Synchronize#error`. What then happens does however depend on the implementation of the Synchronize implementation. 

So you could do the Following:

```java
new AsynchExample().someAsynchTask().synchronize();
```

which will block the current Thread until the someAsynchTask is finished and states `Synchronize#goOn`. Of course you can implement your own Awaiting instance, if you do not like the current one.

## Advantages

### What is the advantage over Thread.join();?

Well, first of all, you do not have to know the Thread, secondly you can pass it right where you need it and thirdly you can Reset and therefor reuse this Synchronize instance.

Further more you can create an SynchronizeNullObject by doing either of those opperations:

```java
Synchronize synchronize;

// Universal, not changeable instance of EmptySynchronize is returned.
// This safes some bits of Memory.
synchronize = Synchronize.empty();
synchronize = new EmptySynchronize();
```

This allows you to return an Awaiting, even when you do not have to do the work.

So, if you have a result leading and normally would execute the work asynchronously, you might just return a Synchronize.empty and other Threads, needing some result of you work can grab it. This decouples the outer threads from the work internally done and still allow for some fancy cache-like-systems.

### What is the advantage over the Future class

You keep the power of when the execution is happening to your self. This means the Awaiting is not coupled to an asynchronous task and you decide how and when the asynchronous task is started (most likely internally). The Awaiting interface is a simple message system to let other processes know, when a certain asynchronous work is done, not when it is started.

Also provided is an AbstractSynchronize, which utilizes the `java.util.concurrent.CountDownLatch`.