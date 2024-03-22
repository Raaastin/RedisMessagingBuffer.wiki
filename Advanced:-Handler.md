# Prerequisite
Get familiar with [Getting Started](https://github.com/Raaastin/RedisMessagingBuffer/wiki/Getting-Started)

# Handlers

Messaging Buffer allows you to create Handler classes.
A Handler is a class dedicated to handle received request sent from a Buffer class.

## Create a Handler
Your handler classe shall inherite from the abstract class HandlerBase<TRequest>.
Your handler class shall override the Handle method. 

Handle() method is executed when a request is received. 
Handle() method shall send a response by calling Respond method from the base class.

```
public class HelloWorldHandler : HandlerBase<HelloWorldRequest>
{
    public HelloWorldHandler(ILogger<HelloWorldHandler> logger, IMessaging messaging) : base(logger, messaging)
    {
    }

    public override async void Handle(string correlationId, HelloWorldRequest request)
    {
        _logger.LogTrace($"Handle: {nameof(HelloWorldHandler)}");

        await base.Respond(correlationId, new HelloWorldResponse(correlationId)
        {
            InstanceResponse = $"Hello from {Environment.UserName} - from a handler."
        });
    }
}
```

## Register handlers
**Note**: if you are using the automatic configuration, skip this handler registration section. 
As long as your Handler is correctly inheriting from HandlerBase, it's automatically registered.

Register handler in application Startup: 
Handler(s) can be registered using 3 ways. 

Register a single Handler
```
var services = builder.Services;
services.AddMessagingBuffer(Configuration, "Redis", (cfg) =>
{
    cfg.AddBuffer<HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse>();
    cfg.RegisterHandler<HelloWorldRequest, HelloWorldHandler>();
})
```
or
```
var services = builder.Services;
services.AddMessagingBuffer(Configuration, "Redis", (cfg) =>
{
    cfg.AddBuffer<HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse, HelloWorldHandler>();
})
```

Register all handlers at once
```
var services = builder.Services;
services.AddMessagingBuffer(Configuration, "Redis", (cfg) =>
{
    cfg.AddBuffer<HelloWorldRequestBuffer, HelloWorldRequest, HelloWorldResponse>();
    cfg.RegisterHandlers();
})
```

The RegisterHandlers() method will add, as Singleton service, every type that uses the "Handler" attribute.

## Subscribe handlers
by default, there is no messaging subscription that links a handler and a request. 
Subscribe handlers

```
_messaging.SubscribeHandlers();
```
or
```
_messaging.SubscribeHandler<THandler, TRequest>();
```
This will call the Subscribe() method from every Handler (or the specified Handler). 
Subscribe method performs a messaging request subscription and maps the Handler() method with a request received.