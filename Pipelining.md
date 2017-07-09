Pipelining is the central system, inside the Communication Registration.

Upon calling:

```java
communicationRegistration.register(TestObject.class);
```

the CommunicationRegistration checks, whether or not this Communication for the given Class is specified. If not, it will create an <code>ReceivePipeline</code> instance and map it to the provided class. With that step done, the Communication for the Object <code>TestObject</code> is now specified and can be called. It will (idependent of the prvious, possible creation) than return the instance of that pipeline and you can modify it in whatever fashion you like. You can add an OnReceive (to the head or tail), clear the pipeline or bind it to an handler. Let's go over the functions in detail.

## Adding OnReceive to the ReceivePipeline

If you just got the Pipeline, you can add some OnReceive(Single/Triple/) to it. Let's imagine the following code:

```java
CommunicationRegistration communicationRegistration = ...
OnReceive<TestObject> onReceive = ...

ReceivePipeline<TestObject> pipeline = communicationRegistration.register(TestObject.class);
// Add to the head of the pipeline
pipeline.addFirst(onReceive);
```

We register the communication and add our <code>onReceive</code> to it. Of course we can write it in a functional style like this:

```java
CommunicationRegistration communicationRegistration = ...
OnReceive<TestObject> onReceive = ...

communicationRegistration.register(TestObject.class).addFirst(onReceive);
```

Other than the <code>addFirst</code> method, we can also utilize one of the following methods:

```java

CommunicationRegistration communicationRegistration = ...
OnReceive<TestObject> onReceive = ...

ReceivePipeline<TestObject> pipeline = communicationRegistration.register(TestObject.class);
// Add to the tail of the pipeline
pipeline.addLast(onReceive);
// Add to the head of the pipeline, but only if it is not already registered
pipeline.addFirstIfNotContained(onReceive);
// Add to the tail of the pipeline, but only if it is not already registered
pipeline.addLastIfNotContained(onReceive);
```

In the last snipped, we would have registered <code>onReceive</code> only once, becaue the second and third statement would not be finished propperly.

### Error while registering(add*IfNotConained())

If you try to register an OnReceive(Single/Triple/) using the <code>.add*IfNotContained(onReceive)</code> method and the communication already contains the onReceive instance anywhere inside the ReceivePipeline, the method <code>onAddFailed</code> will be called. This method is provided by the CanBeRegistered interface and is initialized with nothing by default. The OnReceive-interface-family implements CanBeRegistered

## Open / Close / Seal

An existing ReceivePipeline can be oppend, closed and sealed. By default a ReceivePipeline is open and not sealed.

You change the state via: <code>.open()</code>, <code>.close()</code> and <code>.seal()</code>

An open ReceivePipeline accepts all additions wile a closed ReceivePipeline does not accept any new additions. Sealing permanently fixes the state of open/close and is not reversable. It makes the ReceivePipeline (sort of) immutable. Additions or clearings to the ReceivePipeline are not possible if first closed and than sealed, whilst an first opened and than sealed ReceivePipeline will always be open for addition, no matter what you try to change.

An mission-critical Communication, that should not be tinkered with later at rutime, would be defined like this:

```java
// All handlers that are needed in a List
List<OnReceive<Critical>> list = ...
CommunicationRegistration communicationRegistration = ..
Class<Critical> criticalClass = Critical.class

// Some other stuff, maybe asynchronous

// synchronize so that this class only has access over the CommunicationRegistration
synchronized(communicationRegistration) {
    if(communicationRegistration.isRegistered(criticalClass)) {
        communicationRegistration.unregister(criticalClass);
    }

    ReceivePipeline<Critical> pipeline = communicationRegistration.register(criticalClass);
    list.forEach(pipeline::addLast);

    pipeline.close();
    pipeline.seal();
}
```

## ReceivePipelineHandlerPolicy

The <code>ReceivePipelineHandlerPolicy</code> is an enum, that describes the behavior of the <code>.to()</code> method of the ReceivePipeline and can be set via <code>.setReceivePipelineHandlerPolicy()</code>. With that method, you can add real methods of existing Objects to handle (part of) a Communication (in an com.google.guava.EventBus style). Those handler-methods can be registered in the following way:

```java
class Test {
    // the name is irrelevant
    // Also, you can get the Session and Connection injected, by declaring it in the method.
    @ReceiveHandler
    public void handle(TestObject testObject) {
        // do something with this ..
    }
}

public class Main {

    private Test test = new Test();

    public void register(CommunicationRegistration communicationRegistration) {
        ...
        // other stuff
        ...

        communicationRegistration.register(TestObject.class).to(test);
    }
}
```

The line <code>communicationRegistration.register(TestObject.class).to(test);</code> behaves differntly, depending on the set ReceivePipelineHandlerPolicy. It consist of 3 Types:

<ul>
<li>NOT_ALLOWED</li>
<li>ALLOW_MULTIPLE</li>
<li>ALLOW_SINGLE</li>
</ul>

The line will throw an PipelineAccessException if the ReceivePipeline is set to: NOT_ALLOWED.    
ALLOW_MULTIPLE will accept any number of Methods, handling Objects as well as instances from the OnReceiveFamily.    
ALLOW_SINGLE will clear the existing pipeline of any other handler (OnReceive or method), than add it to handle the Communication and lastly close and seal the pipeline, so that this method and this method only will handle the Communication for that ReceivePipeline.