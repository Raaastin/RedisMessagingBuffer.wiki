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

Finally, the Handler class shall use the "Handler" attribute (full name: HandlerAttribute). 
This attribute is used later for Handler registration.

```
[Handler]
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
Register handler in application Startup: 

```
var services = builder.Services;
services.RegisterHandlers();
```

The RegisterHandlers() method will add, as Singleton service, every type that uses the "Handler" attribute.

## Subscribe handlers
by default, there is no messaging subscription that links a handler and a request. 
Subscribe handlers

```
_messaging.SubscribeHandlers();
```
This will call the Subscribe() method from every Handler. 
Subscribe method performs a messaging request subscription and maps the Handler() method with a request received.