# Push, or: Sending from Server to Client without a request from the Client.

Ofcourse, you can simply realize this, by adding sub-routines, that handle stuff and than send stuff, but you can also use the internal Registration. Now, what do i mean?

As stated in the previous section, the Client can send a "registration" to the Server. This is handled internaly and you are now free to use one of 2 thing. But let's start at the beginning.

Lets assume, the following happend:    
The Client did the following
```java
clientStart.send().registrationToServer(TestObject.class, new TestObserver());
```    
and the Test-Observer looks something like this:

```java
class TestObserver extends AbstractCacheObserver<TestObject> {

        public TestObserver() {
            super(TestObject.class);
        }

	@Override
	public void newEntry(TestObject testObject, Observable observable) {
		System.out.println("[NEW ENTRY] Received push from Server about: " + testObject);
	}

	@Override
	public void updatedEntry(TestObject testObject, Observable observable) {
		System.out.println("[UPDATE] Received push from Server about: " + testObject);
	}

	@Override
	public void deletedEntry(TestObject testObject, Observable observable) {
		System.out.println("[DELETED] Received push from Server about: " + testObject);
	}
}
```

Here you see one new thing, the AbstractCacheObserver-class. This class provides you 3 functions, which sectiones an event in the cache into 3 seperate events. Think about it, you can add something new to the cache, update something existing or delete something existing.

This TestObserver does nothing else than outputing the events to System.out, this is why we do not save this Observer anywhere else.

And now let's imagine, we wanted to send a new instance of TestObject to all Clients, that wanted to receive said class. Now we have to ways of doing it.

1. <code>serverStart.distribute().toRegistered(new TestObject());</code>
2. <code>serverStart.cache().addAndOverride(new TestObject());</code>

Both result in the Client receiving the new TestObject. Whilst the first seems to be an clean and easy to understand method, the second one is to be prefered. Why?

If we saved an instance of TestObject into the Cache bevore the Client send a "registerToServer" request, he will automatically receive the last known object of this. Try to think about those Registrations as a sort of Chanel. What ever happend bevorhand will be send to the Client.

The first one is to be used in Resource-poor environments. As the Cache used is a low-level-cache, meaning a cache that is not handleing the resource (this has to be done outside of this module), it can, if used wrong, be verry verry resource hungry.

----

# Push without cache or registration requirements

Of course, NetCom2 provides multiple other ways of sending something to multiple/all clients.

The first (and most clean) way, would be to use and maintain a custom "User" Object, which is decoupled using an Inteface. This User would aggregate the (Session)[https://github.com/ThorbenKuck/NetCom2/wiki/Session] and provide functions to interact with a certain user. The Object would be created (once the client connects)[https://github.com/ThorbenKuck/NetCom2/wiki/Client-Handling].

Some design choices however do not allow for that. You could do several other things in this case. But most of them follow this principle:    
Check the ServerStart ClientList and filter for specific criteria.

You could implement this behaviour manually. It would look like the following:

```java
ServerStart serverStart = ...
for(Client client : serverStart.clientList()) {
    if(matchesCriteria(client)) {
        // Do something with the client
    }
}
```

This however is already implemented. You could (in theory) use the `Distributor` interface.

The Distributor interface is reached by calling `ServerStart#distribute` and provide multiple functions to send Objects to certain clients. Following is an example of only some of the methods provided by the Distributor:

```java
ServerStart serverStart = ...
TestObject object = ...
Distributor distributor = serverStart.distribute();

// Send to all connected Clients
distributor.toAll(object);
// Send to all connected Clients which have a session, that returns on if Session#isIdentified 
distributor.toAllIdentified(object);
// Send to all connected Clients which DO NOT meat the criteria
distributor.toAllExcept(object, session -> session.isIdentified);
// Send to all connected Clients which DO meat all provided criteria
distributor.toAllExcept(object, session -> session.getIdentifier().equals("Test"));
```

As you might have realized, the wording is choosen in a way, which allows for more readability whilst using the functional style.

### Problems

The distributor is not designed to handle other connections. The interface only allows you to send a message over the DefaultConnection, which is automatically established and only closed once the Client disconnects (therefor always present). This is a design choice which might be enhanced in the near future. Currently this framework wants to discourage Connections, this is the reason that the Distributor is limited to the DefaultConnection.

Once NIO is integrated, this feature might be enhanced to allow multiple Connections for the Distributor. NIO will be optionally added, but not enforced until V.2.0