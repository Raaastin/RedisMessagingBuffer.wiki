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