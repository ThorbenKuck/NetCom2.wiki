# The Session Events.

A Session event is a certain event, which can be set and triggered.    
This event is identified by an certain Class and can do anything you would like it to do. To access an Session event, you would state the following:
```java
Session session = ...
Pipeline<ToHandle> pipeline = session.eventOf(ToHandle.class);
```

This Pipeline can be handled as any other Pipeline. You can add Consumer to this pipeline and link them to an condition.

```java
Session session = ...
Pipeline<ToHandle> pipeline = session.eventOf(ToHandle.class);
// Add consumer to handle the object that this event is about and state that it should only be executed, if a certain requirement is met
pipeline.addFirst(toHandle -> ...).withRequirement(toHandle -> ...);
// You can also clear this pipeline or reset it as with any other pipeline
pipeline.clear();
pipeline.close();
pipeline.seal();
```

Or as a one-liner

```java
Session session = ...
session.eventOf(ToHandle.class).addFirst(toHandle -> ...).withRequirement(toHandle -> ...);
```

Since this Session, which holds the Event is the same across all communication, you can trigger the communication whenever you like it like this:

```java
Session session = ...
ToHandle toHandle = ...
session.triggerEvent(ToHandle.class, toHandle);
```

## Applications

Some Applications of this might be:

An universal Login-System, some other recurrently events or some decoupled actions, that you want to trigger and maybe modify it at runtime.