This is the section about how you can realize a pull-system.

The important interface to look at is: de.thorbenkuck.netcom2.network.client.Sender. This interface is instanciated within the ClientStart.

This interface provides you with 3 functions.

1. objectToServer(Object o)
2. registrationToServer(Class clazz, Observer observer)
3. unRegistrationToServer(Class clazz)

The first one is straigth forward. You simply send something, that has to be specified at the Server-side.    
Remeber, you specify a Communication with    
```java
ServerStart.getCommunicationRegistration.register(MessageObject.class).addLast((session, o) -> {}); 
```    
The Server can, in return, answer using either    
```java 
session.send(new AnswerObject());
```     
or    
```java 
distributor.toSpecific(/* ... */) ;
```    
whilst the user is correctly injected into each OnReceive implementation.

As a tip, if you register Communications at the ClientStart, you can also get an "Session"-object injected. This is the Clients-Representation of the Server.

The second and third one are a bit more tricky. What do i mean with "registration"?    
Well, you, as a Client, can register to a specific Class. The Observer, you specifie at the method-call, is called, when a new Object arrives. At the Server-Side you can than simply say "distributor.toAllRegistered()" and they will find theyr way. However, you can also use an internal Cache, tho this is further detailed in the next Section, Push.

Now, basically you now know everything about pull. At the ClientSide send and at the ServerSide, answer it. Now you can get into the sweet stuff, Push.

------
Procedural Style

If you want to Synchronize the whole Process and wait for something specific, you can just as easly do that. Imagine the following snipped:

```java
clientStart.send().objectToServer(new Login());
doImportantWorkAfterLogin();
```
and let's further imagine, doImportantWork is pending on the response from the Server in form of a LogedIn-Object. If you wanted to realize this procedural, here is how you code it:

```java
clientStart.send().objectToServer(new Loging).andWaitForReceiving(LogedIn.class);
doImportantWorkAfterLogin();
```
What now happens, is pretty straigth forward. It Synchronizes the whole process. doImportantWork() will only be called, if you receive any kind of LogedIn-Response from the Server. Ofcourse, you would have to deal with the consequence of not having the option to Await a FailedLogedIn-Object.