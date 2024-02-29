# Redis Messaging Buffer

## What is it
Redis Messaging Buffer is a .NET Core Library used to send request and response through Redis pub/sub service. 

It provides a simple implementation of "buffer" class that allows a single sent request to wait for more than one single response.

A buffer works by publishing a request to a Redis server. Any subscriber shall handle the request, then publish their response. All responses are published through a temporary specific channel which is subscribed only by the buffer.

Redis Messaging Buffer depends from Redis.StackExchange to perform basic operation (subscribe and publish)