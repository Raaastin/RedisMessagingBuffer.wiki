This page describe show pub sub are used in order to make a buffer.

# Publish/Subscribe
Get familiar with Pub/Sub
https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern
https://redis.io/docs/interact/pubsub/

# Buffer concept
In Messaging.Buffer lib, a buffer is an object that contains a **Request** to be sent, exposes a **SendRequestAsync** method, and contains also the **ResponseCollection** that will be automatically filled with responses. 

When calling for **SendRequestAsync**, the method returns an aggregated Response build from the ResponseCollection. 

The Send method is responsible to send the request, wait for response and aggregate the result. 

# Using pub/sub
In order to achieve the previous concept, various subscription are made.  Some subscription are explicit and persitent, some other are temporary and automated. 

## Persistent subscriptions: 
Persistent subscriptions should be made at the start of the application and should not be dropped. 
Those subscriptions ensure that your application instances are all listening for incomming request. 
In the Getting Started example (https://github.com/Raaastin/RedisMessagingBuffer/wiki/Getting-Started) The subscription to HelloWorldRequest is a persistent subscription. It's done explicitely when the application start. 

## Temporary Subscription: 
Each time a buffer send a request, it performs a temporary subscription to a temporary channel. 

This channel is dedicated for listening to any incoming responses. In the Getting Started section, when after publishing the HelloWorld Request, the HelloWorld buffer subscribe to a channel "Response:[uniqueTemporaryId]".

All those temporary subscriptions are automatically made by the buffer. 

## Detail of subscriptions
- When using Messaging.Buffer, all of your application instances will subscribe to pub/sub channel "Request:\*:\*".
- (optional) it's possible to perform several independant subsciption instead (ex: "Request:\*:RequestA", "Request:\*:\RequestB", etc)
- Each time a buffer is created, on sending the request, the buffer will subscribe to channel "Response:\[your.buffer.unique.id\]" in order to handle all incoming responses
- Each instance of the application, on request received, shall handle the request and respond to channel "Response:\[your.buffer.unique.id\]"
- Once all responses are received, or after a time out delay, the channel "Response:\[your.buffer.unique.id\]" is unsubscribed by the buffer, the responses are aggregated and returned.