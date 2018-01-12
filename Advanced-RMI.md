This Framework enables you to use a generic Remote Method Invocation (RMI). 

The advantage over the Java RMI is, that NetCom2 utilizes Proxys (therefor is generic) and its own communication mechanism. Changing the serialization, changing from RMI to reactive style and even cutting the RMI out completely is way more easy than if you where using the Java RMI. Even the Encryption is applied to the NetCom2-RMI.

This RMI is always using the DefaultConnection. It is planed to make it interchangeable in the near future.

```java
class ExampleClient {
    public static void main(String[] args) throws Exception {
        ClientStart clientStart = ClientStart.at(4444);
        clientStart.launch();

        Test test = clientStart.getRemoteObject(Test.class);
    }
}
```