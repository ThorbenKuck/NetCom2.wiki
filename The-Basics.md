This framework is desinged to provide an easy breading-ground for Client-Server communication. However, you don't have to handle it like a basic starter framework. Let's dive deeper, shall we?

## Do some stuff between each connected Client

You can do something between each connection like... i dunno.. but you can do it! There is another function in the ServerStart interface, that gives you the Option to!

We have seen the "acceptAllNextClients()" function, however, there is also a "acceptNextClient()" function. Yep, you could create something like:

```java
while(someCondition) {
    try {
        serverStart.acceptNextClient();
    } catch(ClientConnectionFailedException e) {
        e.printStackTrace();
    }
    someStuff();
}
```

## ClientStart specifications

While using NetCom2, you may experience some difficulties getting the Client to do what you want. Take the following example:

```java
class Test {
    public static void main(String[] args) throws Exception {
        ClientStart clientStart = ClientStart.at(address, port);
        clientStart.getCommunicationRegistration()
                       .register(TestObject.class)
                       .addFirst(System.out::println);
        clientStart.launch();
        Sender.open(clientStart)
                       .objectToServer(new TestObject("hi!));
    }
}
```

Imagine the Server to be a simple echo Server. What would you expect to happen?

I believe, you would imagine the programm to print "hi!". But acutally, in nearly all cases, the programm exists with error code 0. Why is that?

The ClientStart and all required Threads for it to funtion are [daemon threads](https://stackoverflow.com/questions/2213340/what-is-a-daemon-thread-in-java). This means, that is you have no none-daemon threads running, the programm will just finish. This means, that you do not need to worry about "shutting down the ClientStart", but you do have to worry about keeping it allive.

The same does not apply to the ServerStart. Upon calling `ServerStart#acceptAllNextClients`, the ServerStart creates and maintains a ThreadPool, that is non-daemon. This is done in line with the design-principle of NetCom2. First you define communication protocolls and afterwards you "forget" about those and just let your application run itself. So `ServerStart#acceptAllNextClients` will be the last statement in you code, only followed by something like cleanup or an information about the Server beeing shut down.

## Default CommunicationRegistration

The CommunicationRegistration-interface provides functions to specify Communication-Aspects based on Message-Objects. It uses the Pipeline pattern to let you create as many handlers for a communication as you like.
However, let's imagine, you did not specify the communication for a new class, let's call it <code>TestObject2</code>. What happens?

At a clean and basic implementation, the <code>DefaultCommunicationRegistration</code> (implementation of CommunicationRegistration) will throw a <code>CommunicationNotSpecifiedException</code>, so it basically tells you: "You forget to tell me what to do!"

But imagine that you wanted to decouple your code from these handlers and you desperately wanted to use the google-guave EventBus. You do not have to specify every single Message-Object, you can tell the CommunicationRegistration to send it to the EventBus if nothing is registered for it. You do that by telling it:
<code>getCommunicationRegistration().addDefaultCommunicationHandler(eventBus::post);</code>
Now, every time, you do receive a message-object of an unspecified Communication, the CommunicationRegistration will than post that received Object onto the eventBus. Note however, that you would have no refference to the Session in this way! You would have to specify a certain wrapper class.

Note: It is not a good idea to send the Session over the Network (i.e. encapsulate it **before** sending)! Even tho the Session may be updated and send from Client to Server, this is in most cases a very bad idea. The Session is maintained according to its instance, not to equals. You will never get a malicious Session injected while using the provided Session from the CommunicationRegistration. If you accept Sessions that are beeing send over the Network and accept those, you may open yourself for potential inpersonation attacks or other problems (it depends how you handle Sessions in your code).     
Absolutely do use the Session that is injected upon receiving an object. It will be the same for the same client, even over multiple Connections.

## Send Message-Object from the Server to a/all/some Client(s)

This is possible, due to the <code>Distributor</code> interface. You can use it, via: <code>Distributor.open(serverStart);</code>. It provides some function like <code>toSpecific()</code>, <code>toAll()</code> and <code>toAllExcept()</code>. Those functions utilize the Java 1.8 predicate.