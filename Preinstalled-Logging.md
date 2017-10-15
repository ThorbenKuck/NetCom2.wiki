NetCom2 Comes with several preinstalled Logging-implementations. Each of those implementations is reachable by stating: <code>Logging.[...]</code> whilst Logging is the <code>com.github.thorbenkuck.netcom2.network.interfaces</code> Interface. Those are:

<details style="background-color: lightgrey; margin-bottom: 10px;">
<summary>Logging.callerTrace()</summary>
Logging.callerTrace() is simmiliar to Logging.trace(). It prints out every depth of the Logging framework.

<b>HOWEVER</b> this prints out, which method triggered the logged message. So if you state:

```java
NetComLogging.setLogging(Logging.callerTrace());
ClientStart.launch(); 
```

the output will look like Logging.trace() with the addition that you can see the exact Class, which called it. This looks a little something like this:

<code>[2017-10-15T15:21:42.332] (Thread[main,5,main]) DEBUG :  [com.github.thorbenkuck.netcom2.network.client.ClientStartImpl]  DEBUG : Connecting to server ..</code>

<b>NOTE</b>

This logging uses reflections to find out, which Class is calling it, so use it with care!
</details>