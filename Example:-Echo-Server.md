Example:

Following, you see a 3-Class echo-Server-example.

```java
import de.thorbenkuck.netcom2.exceptions.StartFailedException;
import de.thorbenkuck.netcom2.network.client.Sender;
import de.thorbenkuck.netcom2.network.interfaces.ClientStart;
import de.thorbenkuck.netcom2.network.shared.comm.CommunicationRegistration;

import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

public class EchoClientTest {

	/**
	 * Used, to send TestObject every second to the Server
	 */
	private static ScheduledExecutorService scheduledExecutorService = Executors.newSingleThreadScheduledExecutor();

	public static void main(String[] args) {
		// Create the ClientStart
		ClientStart clientStart = ClientStart.of("localhost", 8888);

		// Simply print out, what you received from the Server
		register(clientStart.getCommunicationRegistration());

		try {
			// Launch it
			clientStart.launch();
		} catch (StartFailedException e) {
			e.printStackTrace();
			System.exit(1);
		}
		// If launched, schedule the sending every 1 second
		schedule(clientStart.send());
	}

	private static void schedule(Sender send) {
		scheduledExecutorService.scheduleAtFixedRate(() -> send.objectToServer(new TestObject("Hello!")), 1, 1, TimeUnit.SECONDS);
	}

	private static void register(CommunicationRegistration communicationRegistration) {
		communicationRegistration.register(TestObject.class).addFirst(((user, o) -> System.out.println("Server send: " + o.getHello())));
	}

}
```

```java
import de.thorbenkuck.netcom2.exceptions.ClientConnectionFailedException;
import de.thorbenkuck.netcom2.exceptions.StartFailedException;
import de.thorbenkuck.netcom2.network.server.ServerStart;
import de.thorbenkuck.netcom2.network.shared.User;
import de.thorbenkuck.netcom2.network.shared.comm.CommunicationRegistration;

public class EchoServerTest {
	
	private static ServerStart serverStart;

	public static void main(String[] args) {
		// Create the Server at Port 8888
		serverStart = ServerStart.of(8888);

		// And tell the Server, to always send back the Command, he received
		register(serverStart.getCommunicationRegistration());
		try {
			// Than launch the Server, connecting him to the specified port
			serverStart.launch();
			//And accept the connecting clients
			serverStart.acceptAllNextClients();
		} catch (ClientConnectionFailedException | StartFailedException e) {
			e.printStackTrace();
			System.exit(1);
		}
	}

	private static void register(CommunicationRegistration communicationRegistration) {
		// Alternative:
		// This will echo anything to all Clients.
		// communicationRegistration.addDefaultCommunicationHandler(o -> serverStart.distribute().toAll(o));
		
		communicationRegistration.register(TestObject.class).addFirst(User::send);
	}
}
```

```java
import java.io.Serializable;

public class TestObject implements Serializable {

	private String hello;

	public TestObject(String hello) {
		this.hello = hello;
	}

	public String getHello() {
		return hello;
	}
}
```