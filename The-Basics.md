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

## Default CommunicationRegistration

The CommunicationRegistration-interface provides functions to specify Communication-Aspects based on Message-Objects. It uses the Pipeline pattern to let you create as many handlers for a communication as you like.
However, let's imagine, you did not specify the communication for a new class, let's call it <code>TestObject2</code>. What happens?

At a clean and basic implementation, the <code>DefaultCommunicationRegistration</code> (implementation of CommunicationRegistration) will throw a <code>CommunicationNotSpecifiedException</code>, so it basically tells you: "You forget to tell me what to do!"

But imagine that you wanted to decouple your code from these handlers and you desperately wanted to use the google-guave EventBus. You do not have to specify every single Message-Object, you can tell the CommunicationRegistration to send it to the EventBus if nothing is registered for it. You do that by telling it:
<code>getCommunicationRegistration().addDefaultCommunicationHandler(o -> eventBus.post(o));</code>
Now, every time, you do receive a message-object of an unspecified Communication, the CommunicationRegistration will than post that received Object onto the eventBus. Of course you can also write this with a MethodReffernce. 

## Send Message-Object from the Server to a/all/some Client(s)

This is possible, due to the <code>Distributor</code> interface. You can get it, via: <code>ServerStart.distribute()</code>. It provides some function like <code>toSpecific()</code>, <code>toAll()</code> and <code>toAllExcept()</code>. Those functions utilize the Java 1.8 predicate.