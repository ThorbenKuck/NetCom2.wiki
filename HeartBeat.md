# HeartBeat

## About

The HeartBeat is a mechanism, which lets you create an recurring "Tick" in fixed time-intervalls. You can, for example, send out an Update of some data, every Second.    
The HeartBeat is an Bruteforce attempt and most likely not used verry often. It takes of Resources to update something every x TimeUnits

## Using an HeartBeat

You can create an HeartBeat, by stating the following:

```java
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<Type> heartBeat = heartBeatFactory.produce();
```

The first line creates an HeartBeatFactory, which instantiates the HeartBeat and the second line creates the HeartBeat. Now, note that you have to state the Generic-Type of what is going through the HeartBeat. Let's take the <code>String</code> class as an example!

```java
String test = "Test";
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.run(test);
```

The line <code>heartBeat.run(test);</code> will now start the HeartBeat blockingly. If we wanted to let the HeatBeat run asynchronously, we could state:

```java
heartBeat.parallel().run(test);
```

But now the HeartBeat will tick once every Second after a delay of 1 Second. If we wanted to, let's say, let it tick only every Minute, we would configure the HeartBeat like this:

```java
String test = "Test";
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.configure()
         .tickRate()
         .times(1)
         .in(1, TimeUnit.MINUTE);

heartBeat.run(test);
```

or, in one line:

```java
String test = "Test";
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.configure()
         .tickRate()
         .times(1)
         .in(1, TimeUnit.MINUTE)
         .then()
         .run(test);
```

If you started this HeartBeat using <code>.parallel()</code> you can than stop it, by stating <code>HeartBeat.stop()</code> from withing the same Thread as you started it. But if you wanted to stop it if you let is run without <code>.parallel()</code>, you would have to provide stop conditions. You can configure conditions by stating:

```java
String test = "Test";
Predicate<String> predicate = ...
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.configure()
         .tickRate()
         .times(1)
         .in(1, TimeUnit.MINUTE)
         .and()
         .run()
         .onlyIf(predicate)
         .then()
         .run(test);
```

Now we tell it, to only run, if the predicate we provided is met. If you run any of the previous examples, you will see absolutly nothing. This comes from the fact, that we did not specify what to do with this String that we run. We can do it by either:

```java
String test = "Test";
Predicate<String> predicate = ...
Consumer<String> consumer = ...
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.configure()
         .run()
         .setAction(consumer)
         .then()
         .run(test);
```

or:

```java
String test = "Test";
Predicate<String> predicate = ...
Consumer<String> consumer = ...
HeartBeatFactory heartBeatFactory = HeartBeatFactory.get();
HeartBeat<String> heartBeat = heartBeatFactory.produce();
heartBeat.run(test, consumer);
```

And of course you can Chain those statements as you like. In this example i want to print out "Test", 3 times in a Second, but only every 3. tick (so basically every second):

```java
heartBeat.configure()
	 .tickRate()
	 .times(3)
	 .in(1, TimeUnit.SECONDS)
	 .and()
	 .run()
	 .setAction(o -> {
             System.out.println(i + ": " + o);
	     i++;
         })
	 .and()
	 .run()
	 .until(o -> i > 10)
	 .and()
	 .run()
	 .onlyIf(o -> {
             // If it would not be increased by the action,
             // increase i manually
	     if (i % 3 != 0) {
	         i++;
	     }
	     return i % 3 == 0;
	 })
	 .then()
	 .run("Test");
```

This example shows of, how multiple statements can be chained. Of course, i could have stated this differently to tick only once every second, but this is just an example.

## Interaction with other parts

If you have a parallely started HeartBeat, that consumes a Session and want to save it anywhere, you can call <code>Session.addHeartBeat(HeartBeat<Session>)</code> and link it to the Session.