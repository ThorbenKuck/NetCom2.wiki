Push, or: Sending from Server to Client without a request from the Client.

Ofcourse, you can simply realize this, by adding sub-routines, that handle stuff and than send stuff, but you can also use the internal Registration. Now, what do i mean?

As stated in the previous section, the Client can send a "registration" to the Server. This is handled internaly and you are now free to use one of 2 thing. But let's start at the beginning.

Lets assume, the following happend:    
The Client did the following
```java
clientStart.send().registrationToServer(TestObject.class, new TestObserver());
```    
and the Test-Observer looks something like this:

```java
class TestObserver extends AbstractCacheObserver {
	@Override
	public void newEntry(NewEntryEvent newEntryEvent, Observable observable) {
		System.out.println("[NEW ENTRY] Received push from Server about: " + newEntryEvent.getObject());
	}

	@Override
	public void updatedEntry(UpdatedEntryEvent updatedEntryEvent, Observable observable) {
		System.out.println("[UPDATE] Received push from Server about: " + updatedEntryEvent.getObject());
	}

	@Override
	public void deletedEntry(DeletedEntryEvent deletedEntryEvent, Observable observable) {
		System.out.println("[DELETED] Received push from Server about: " + deletedEntryEvent.getCorrespondingClass());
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

The first one is to be used in Resource-poor environments. As the Cache used is a low-level-cache, meaning a cache that is not handleing the resource (this has to be done outside of this module), i can, if used wrong, be verry verry resource hungry.

----

TODO: Make an gerneric observer!