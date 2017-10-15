NetCom2 Comes with several preinstalled Logging-implementations. Each of those implementations is reachable by stating: <code>Logging.[...]</code> whilst Logging is the <code>com.github.thorbenkuck.netcom2.network.interfaces</code> Interface. Those are:

<details>
<summary>Logging.trace()</summary>
Logging.trace() willprint out every little bit of what should be logged. The Logging of an unsuccessful clientstart using this code:

```java
NetComLogging.setLogging(Logging.disabled());
ClientStart clientStart = ClientStart.at(address, port);
NetComLogging.setLogging(Logging.trace());
clientStart.launch();
```

looks like this:    

<code>[2017-10-15T15:44:30.597] (Thread[main,5,main]) DEBUG : Connecting to server ..</code>    
<code>[2017-10-15T15:44:30.602] (Thread[main,5,main]) TRACE : Trying to establish Connection ..</code>    
<code>[2017-10-15T15:44:30.602] (Thread[main,5,main]) DEBUG : Trying to establish connection to :0</code>    
<code>[2017-10-15T15:44:30.602] (Thread[main,5,main]) TRACE : Creating Socket by SocketFactory ..</code>    
<code>com.github.thorbenkuck.netcom2.exceptions.StartFailedException: java.io.IOException:</code> java.net.ConnectException: Verbindungsaufbau abgelehnt (Connection refused)</code>    

</details>

<details>
<summary>Logging.debug()</summary>
</details>

<details>
<summary>Logging.info()</summary>
</details>

<details>
<summary>Logging.warn()</summary>
</details>

<details>
<summary>Logging.error()</summary>
</details>

<details>
<summary>Logging.callerTrace()</summary>
Logging.callerTrace() is simmiliar to Logging.trace(). It prints out every depth of the Logging framework.

<b>HOWEVER</b> 

This implemenation prints out, which method triggered the logged message. So if you state:

```java
NetComLogging.setLogging(Logging.callerTrace());
ClientStart.launch(); 
```

the output will look like Logging.trace() with the addition that you can see the exact Class, which called it. This looks a little something like this:

<code>[2017-10-15T15:21:42.332] (Thread[main,5,main]) DEBUG :  [com.github.thorbenkuck.netcom2.network.client.ClientStartImpl]  DEBUG : Connecting to server ..</code>

<b>NOTE</b>

This logging uses reflections to find out, which Class is calling it, so use it with care!
</details>