This page describes how pub sub is used in order to make a buffer.

# Publish/Subscribe
Get familiar with Pub/Sub

https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern

https://redis.io/docs/interact/pubsub/

# Buffer concept
In Messaging.Buffer lib, a buffer is an object that contains a **Request** to be sent, exposes a **SendRequestAsync** method, and contains also the **ResponseCollection** that will be automatically filled with responses. 

When calling for **SendRequestAsync**, the method returns an aggregated Response build from the ResponseCollection. 

The Send method is responsible to send the request, wait for response and aggregate the result. 

# Using pub/sub
In order to achieve the previous concept, various subscriptions are made. Some subscriptions are explicit and persistent, some others are temporary and automated. 

## Persistent subscriptions: 
Persistent subscriptions should be made at the start of the application and should not be dropped. 
Those subscriptions ensure that your application instances are all listening for incomming request. 
In the Getting Started example (https://github.com/Raaastin/RedisMessagingBuffer/wiki/Getting-Started) the subscription to HelloWorldRequest is a persistent subscription. It's done explicitely when the application starts. 

## Temporary Subscription: 
Each time a buffer sends a request, it performs a temporary subscription to a temporary channel. 

This channel is dedicated for listening to any incoming responses. In the Getting Started section, when after publishing the HelloWorld Request, the HelloWorld buffer subscribe to a channel "Response:[uniqueTemporaryId]".

All those temporary subscriptions are automatically made by the buffer. 

## Detail of subscriptions

- Subscribing to "Any Request" makes your application to subscribe to the channel "Request:*:*". (not recommended unless you like switch case)
The associated handling method will be fired each time a buffer publish its request, of any type.

- Subscribing to a Request (ex: MyRequest.cs) make your application to Subscribe to the channel "Request:*:MyRequest"
The associated handling method will be fired each time a buffer publish a request of type "MyRequest".

Each time a buffer calls for the method SendRequestAsync, the following operations are done in order: 
1. The buffer makes a subscription to a temporary channel "Response:[uniqueId]"
2. The buffer publish the request with channel "Request:[uniqueId]:MyRequest"
3. Additionnaly, the buffer handle itself all incomming responses and is responsible to fill ResponseCollection.
4. After all responses are received, or after a timeout, the subscription to ""Response:[uniqueId]" is closed (unsubscribe)
5. All response are aggregated into a single Response object, which is return as SendRequestAsync's result. 

- Additionnaly, every instance of the application shall handle MyResquest when received, an publish the response.

