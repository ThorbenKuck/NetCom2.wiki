This Framework enables you to use a generic Remote Method Invocation (RMI). 

The advantage over the Java RMI is, that NetCom2 utilizes Proxys (therefor is generic) and its own communication mechanism. Changing the serialization, changing from RMI to reactive style and even cutting the RMI out completely is way more easy than if you where using the Java RMI. Even the Encryption is applied to the NetCom2-RMI.

This RMI is always using the DefaultConnection. It is planed to make it interchangeable in the near future.

Lets say, we want the Client to execute an interface-method, that he knows the signature of, but not the implementation. Let's call it `TestInterface`:

```java
public interface TestInterface {
    String getHelloWorld();
}
```

Now, we want to define what the happens at the execution of `TestInterface#getHelloWorld` without specifically telling the Client what it does. For that, we request an RemoteObject at the Client-side like this:

```java
class ExampleClient {
    public static void main(String[] args) throws Exception {
        ClientStart clientStart = ClientStart.at(4444);
        clientStart.launch();

        TestInterface test = clientStart.getRemoteObject(Test.class);
    }
}
```

This would allow you, to now execute any method that the Interface `TestInterface` has. But the twist is, that the Result will be computed at the Server-side. In the next Stepp we now have to say what should happen, if the `getHelloWorld()` method is called. For that, we have to register this Object at the Server-side like this:

```java
class ExampleServer {

    private static TestInterface testObject = new TestObject();

    public static void main(String[] args) throws Exception {
        ServerStart serverStart = ServerStart.at("localhost", 4444);
        serverStart.remoteObjects().register(testObject, TestInterface.class);
        serverStart.launch();
        serverStart.acceptAllNextClients();
    }

    private class TestImpl implements TestInterface {
        @Override
        public String getHelloWorld() {
            return "Hello World!";
        }
    }
}
```

We now have defined what should happen if `TestInterface#getHelloWorld` method is called, but note, that the `TestImpl` is a private, inner class of the ExampleServer. The Client has no idea, what the execution of this Method will do. All it knows is, that there is a method, that may be called. So if we expand the ExampleClient like this:

```java
class ExampleClient {
    public static void main(String[] args) throws Exception {
        ClientStart clientStart = ClientStart.at(4444);
        clientStart.launch();

        TestInterface test = clientStart.getRemoteObject(Test.class);
        System.out.println(test.getHelloWorld());
    }
}
```

We will see the output

```
Hello World
```

This means, if we change the behaviour of the private inner class TestImpl at the ServerExample, we change the result that the Client gets, without the need to change the signature of the Interface, or of the Implementation and therefor recompiling the Client/Server.

------

### Annotations

Some Annotations help with organizing Stuff. Like `IgnoreRemoteException`. This Section will be written later.

------

## Current State and possible changes

At the current point in time, `ClientStart#getRemoteObject` will always create this proxy, whether or not the implementation is registered at the Server-side or not. An RemoteException will be thrown, if any method of the Proxy is called and the real Object is not registered at the ServerSide. 

This behaviour is implemented, so that in the future, an error-handling my be implemented and the real instances at the Server-side may be interchanged or completly removed at runtime, without fiddling with the ClientStart. 

Planned is also, that those Proxies may be created with a Fallback. Like "If the Client has no registration for that Object, do this". This might look like the following:

```java
ClientStart clientStart = ...
// Same behaviour as today
clientStart.getRemoteObject(Foo.class).now();
// Define what to do, if the Server does not have the Object
clientStart.getRemoteObject(Foo.class).withFallback(() -> someOtherMethod());
```

or it might change to a factory like behaviour:

```java
ClientStart clientStart = ...
// Define what to do, if the Server does not have the Object
clientStart.remoteObjectFactory().addFallback(Foo.class, () -> someOtherMethod());
// Same behaviour as today
clientStart.remoteObjectFactory().create(Foo.class);
```

This is up to discuss. Feel free to submit us your suggestion, what is better and why.

Also, if you have a completely new Idea, feel free to suggest it. Make sure, that you provide an code-example how it should look, explain what it does and say, why it is better the way you imagine it.