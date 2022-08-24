A `BialettiTCPServer` is nothing more than a `BialettiRunnableService` with TCP Server functionality built in. Init, shutdown, handle and exception handler methods work exactly the same way they do in other services.

## The architecture
A `BialettiTCPServer` listens for new connections on a given port. When a client connects, it creates a representation of it by calling the `getNewClient` method (Which is `abstract`, thus user-defined). The `getNewClientMethod` should return a new instance of a class that extends `BialettiTCPServerClient`, this class should also be passed as a generic parameter to the server, as shown here:
```java
public class ConnectedClient extends BialettiTCPServerClient<MyTCPServer> {
    public ConnectedClient(BialettiTCPConnection c, Server s) {
        super(c, s);
    }
}

public class MyTCPServer extends BialettiTCPServer<ConnectedClient> {
    public MyTCPServer(int port) {
        super(port);
    }

    @Override
    protected ConnectedClient getNewClient(BialettiTCPConnection bialettiConnection) {
        return new ConnectedClient(bialettiConnection, this);
    }
}
```