# Out Parameters

Out Parameters are supported, however in case you plan to use those, it is recommended to set the AlwaysWrapJson Config to true:

```csharp
services.AddGenericBackend()
            .ConfigureMiddleware(m =>
            { 
                m.AlwaysWrapJson = true; // Recommended
            })
```

This makes sure you do not break clients when adding an Out Parameter.