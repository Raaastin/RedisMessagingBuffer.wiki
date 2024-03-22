# Requirements
A Redis server running that provides the pub/sub service

# Configuration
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

# Service Registration and configuration
In your application startup, register the service.

```
var services = builder.Services;
services.AddMessagingBuffer(Configuration, "Redis", (cfg) =>
{
    cfg.AddBuffer<HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse>();
})
```
or 
```
var services = builder.Services;
services.AddMessagingBuffer(Configuration, "Redis", (cfg) =>
{
    cfg.AutomaticConfiguration();
})
```
Note: HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse need to be written. See the next section.
Note: AutomaticConfiguration() searches for all existing requests, buffers or handlers and register them.

# Write your first buffer
## Request class
Your request class must implement RequestBase
```
public class HelloWorldRequest : RequestBase
{
}
```

## Response class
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

## Buffer class
Your buffer class must implement RequestBufferBase.

Important: Write your own implementation of Aggregate() method. 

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

## Result example: 
Here is the result of HelloWorld in a small web application. 

Context: 5 instances of HelloWorld app are running as 5 different docker containers (all of them have their own machine name)

![image](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/76802455-8ae8-4f96-9e97-544e584489cd)

The running application is a simple Hello World page. When clicking the button, the Hello World feature is called. (concatenating helloworld from every instances)

![image](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/513bcb1d-f693-43d6-b864-038e95d5f9c8)

The results: 
The button can be clicked from any of the instance, it's always responding with the expected concatenated hello worlds

![image](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/ac6f216a-d9af-490f-bb4c-a010411222f0)
![image](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/6b38e732-567b-4e8e-9339-f270cb39cf78)
![image](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/b826d67a-0be2-4f0f-8178-1e178d0db6ae)

