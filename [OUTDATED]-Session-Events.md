# The Session Events.

Session Events have been removed with V.2.

The times, an event was actually used where so rare, that the introduced overhead was not worth it.

You can achieve the same goal, by introducing abstracted Objects within your Network-package. This is way more elegant, than to create a Pipeline within a Session.

Also, the Session is meant to be an identifying and connecting Object. Introducing such an Workload-intensive mechanism does not match the idea of a Session. Even sending is decoupled through an interface.