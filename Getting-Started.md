# Requirements
A Redis server running that provides the pub/sub service

## Configuration
Add your redis connexion string to your application file.

```
{
  // root of application settings
  "Redis": {
    "RedisConnexionStrings": [
      "localhost:6379"
    ]
  }
}
```

## Service Registration
In your application startup, register the service.

```
var services = builder.Services;
services.AddMessagingBuffer(builder.Configuration, "Redis");
```

## Buffer Registration
In your application startup, register your buffer, request, response classes.
Note: you need to write these classes first. See the next section.

```
services.AddBuffer<HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse>()
```

## Write your first buffer
### Request class
Your request class must implement RequestBase
```
public class HelloWorldRequest : RequestBase
{
}
```

### Response class
your response class must implement ResponseBase
```
public class HelloWorldResponse : ResponseBase
{
    public string InstanceResponse { get; set; }
    public HelloWorldResponse(string correlationId) : base(correlationId)
    {
    }
}
```

### Buffer class
Your buffer class must implement RequestBufferBase.

Important: Write your own implementation Aggregate() method. 

It produces a single ResponseBase.

In this example, the Aggregate method simply concatenates all of the response messages, then return a single Response object.

```
public class HelloWorldRequestBuffer : RequestBufferBase<HelloWorldRequest, HelloWorldResponse>
{
    public HelloWorldRequestBuffer(IMessaging messaging, HelloWorldRequest request, ILogger<HelloWorldRequestBuffer> logger) : base(messaging, request, logger)
    {
    }

    protected override HelloWorldResponse Aggregate()
    {
        var response = new HelloWorldResponse(CorrelationId)
        {

        };

        foreach (var res in ResponseCollection)
        {
            response.InstanceResponse += $"{res.InstanceResponse}\r\n";
        }

        return response;
    }
}
```

## Send the request, wait the responses
Use the service provider to get an instance of buffer. Buffers are transient.
The buffer class contains already an instance of the request. (Transient aswell)
```
public async void RunHelloWorld()
{
    var helloWorldBuffer = _serviceProvider.GetRequiredService<HelloWorldRequestBuffer>();
    var response = await helloWorldBuffer.SendRequestAsync();

    Console.WriteLine(response.InstanceResponse);
}
```

One last step, your request must be handled, and the handler shall publish a response.
To handle the request, subscribe your request and provide a handling method.

```
var messaging = _serviceProvider.GetRequiredService<IMessaging>();
messaging.SubscribeRequestAsync<HelloWorldRequest>(OnHelloWorldRequestReceived);
```

Example of handling method
```
private async void OnHelloWorldRequestReceived(string correlationId, HelloWorldRequest request)
{
    var messaging = _serviceProvider.GetRequiredService<IMessaging>();
    await messaging.PublishResponseAsync(correlationId, new HelloWorldResponse(correlationId)
    {
        InstanceResponse = $"Hello from {Environment.MachineName}"
    });
}
```