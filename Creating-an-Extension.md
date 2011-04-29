This section will demonstrate how to create an Extension for Rexster. Lets start by created a @PingExtension@ and then modify it over the course of the documentation.

```java
@ExtensionNaming(namespace = "ex", name = "ping")
public class Ping extends AbstractRexsterExtension {

    @ExtensionDefinition(extensionPoint = ExtensionPoint.GRAPH)
    @ExtensionDescriptor(description = "A simple ping extension.")
    public ExtensionResponse evaluatePing(@RexsterContext RexsterResourceContext context,
                                          @RexsterContext Graph graph,
                                          @RexsterContext Vertex vertex) {
        JSONObject object = new JSONObject();
        object.put("ping", "pong")
        return ExtensionResponse.ok(object);
    }
}
```

The extension is named using @@ExtensionNaming@ annotation where a namespace and name is provided. A method is provided called @evaluatePing@. This method is attached to the @ExtensionPoint.GRAPH@. Thus, when @http://localhost:8182/graph/ex/ping@ is called, a JSON object is returned that has the key/value ping/pong.