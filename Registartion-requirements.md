# Session requirements

If you Register a certain Communication using the `CommunicationRegistration`, you may specify a condition, which must be satisfied to run this Registration. So you might register 2 actions for what to do with an received `TestObject` and you can specify certain requirements, that must be met, so that only one of those will be executed regularly.

## Defining a requirement

If you want to define a requirement, you can use the return value of `ReceivePipeline.addFirst` or `ReceivePipeline.addLast`, which in fact is a `ReceivePipelineCondition` like this:

```java
CommunicationRegistration registration = ...

registration.register(TestObject.class)
       .addFirst(testObject -> {...})
       .withRequirement(session -> {...});
```

You might get the current Object injected as well like this:

```java
CommunicationRegistration registration = ...

registration.register(TestObject.class)
       .addFirst(testObject -> {...})
       .withRequirement((session, testObject) -> {...});
```

Only the Connection cannot be used within the requirement. But this does not hinder you, to use external variables or conditions!

```java
CommunicationRegistration registration = ...
SomeObject someObject = ...
Predicate<SomeObject> otherPredicate = ...

registration.register(TestObject.class)
       .addFirst(testObject -> {...})
       .withRequirement((session, testObject) -> ... && otherPredicate.test(someObject));
```

## Defining multiple requirements

If you want, you may safe the `ReceivePipelineCondition` and use it multiple times like this:

```java

CommunicationRegistration registration = ...

ReceivePipelineCondition<> condition = registration.register(TestObject.class)
       .addFirst(testObject -> {...});

condition.withRequirement(session -> {...});
condition.withRequirement(session -> {...});
.
.
.
```

Tho this is possible, this is going to be used only in rare cases. You can achieve the same within one predicate.

## Example

Let's assume you have a login system and want to implement, that certain Objects are not executed if an Client is not logged in.

```java
ServerStart serverStart = ServerStart.at(...);

serverStart.getCommunicationRegistration()
      .register(Login.class)
      .addFirst((session, login) -> session.setIdentified(true));
      // only login, if the client isn't logged in already!
      .withRequirement((session, login) -> !session.isIdentified());

serverStart.getCommunicationRegistration()
      .register(TestObject.class)
      .addFirst(login -> { ... });
      // only execute, if the client is logged in!
      .withRequirement(session -> session.isIdentified());
      // Might be written as a method refference
      .withRequirement(Session::isIdentified());
```

This example is incomplete! It simply believes the Server! This is normally not a good idea. Check the password and username if you want to implement such a mechanism.

But now, every registration with the requirement Session::isIdentified() will only execute if first an Login object was received

## Considerations

If you use this mechanism, you should not that, just because you have a predicate, which hinders the execution of a certain OnReceive, this Communication is still considered registered within the CommunicationRegistration. Take this example.

```java
CommunicationRegistration registration = ...

ReceivePipelineCondition<> condition = registration.register(TestObject.class)
       .addFirst(testObject -> System.out.println("Received: " + testObject))
       .withRequirement(testObject -> false);
```

You might now expect a `CommunicationNotSpecifiedException` to be thrown, but this is not the case. Since the ReceivePipeline functions as an individual to the CommunicationRegistration, the CommunicationRegistration will just see that there is a ReceivePipeline and run it. But the ReceivePipeline will simply not execute the stated code. So the communication is specified, but does not meet the <b>internal</b> requirements.