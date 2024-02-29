# Redis Messaging Buffer

## What is it
Redis Messaging Buffer is a .NET Core Library used to send request and response through Redis pub/sub service. 

It provides a simple implementation of "buffer" class that allows a single sent request to wait for more than one single response.
The library hides the pub/sub works and allows the developper to only create a buffer object, send the request, and wait for the result, without the need of dealing with the publish/subscribe works.

Redis Messaging Buffer depends from Redis.StackExchange to perform the basic operations (subscribe and publish)

## Use case

The purpose of Messaging Buffer is to facilitate development of multi instance application. 

When you have an application that runs on several instances for scaling purpose, and each of these have their own ressouces.

As a user, when requesting the application (ex: through an http request), you don't know which instance is holding your requested ressource. You don't know also which instance will be handling your http request.

Whith no multi instance system, your request will either return your resource if your are lucky, or a resource not found response when the request is handled by the 'wrong' instance.

Using Redis Messaging Buffer, any instance can handle the http request, then ask the other instances for the resource, then respond the http request with the result.

### Use case example
User wants the resource A, but unfortunately, its http request is handled by an instance that does not know A.

Pic 1: User requests for the resource A, Instance 1 handles the request and publish a UserWantsA message.
![Request](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/2fa9de0e-6d3b-4f38-8cc5-bae4f36e4df6)

Pic 2: All instances are reading UserWantsA message and respond by publishing their answer.
![request2](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/c2e2e893-ff8f-4ffd-9be9-0fde5e5409ee)

Pic 3: Instance1 is reading all the responses and aggregate all of them into a single response for the user
![Request3](https://github.com/Raaastin/RedisMessagingBuffer/assets/160628718/79f95499-c56c-4310-b5a7-8025a401f4ac)