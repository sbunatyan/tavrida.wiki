### What is Tavrida?


Tavrida is a python library that provides you the ability to build asynchronous services based on RPC.
Besides that, functionality of Tavrida includes publication/subscription logic that allows you to make notifications.
Tavrida uses RabbitMQ as transport for messages (requests, responses, notifications).


### Where can I use Tavrida?


Well, Tavrida is supposed to be used in applications that are built on the principles of SOA or microservice architecture.
The main value of this library is that it's pretty simple and easy scalable. You can start as many instances of your service (or microservice) as you wish and Tavrida will work fine.
As it uses RabbitMQ as a transport, the scalability of Tavrida is limited only by RabbitMQ. Until RabbitMQ can manage with the load, your services work fine.
That's important if you are building the system that consists of many services, that have to talk to each other in asynchronous way.


### Why should I chose Tavrida.


Tavrida is not the only library that provides you the ability to implement async communications between services.
But in Tavrida is based on the ideas of simplicity and purity.
* We refused from usage of libraries based on green threads (greenlet, eventlet, etc). We don't believe that you really need them. Our reasons are:
	1. Linux kernel can manage with context switching on network operations much more efficiently than any library or framework.
	2. When you have lots of services it's important for you to have as much simple logs as it's possible. When all operations are executing sequentially it's much easier to read logs and investigate requests chain.
	3. What happens when your process dies? - You lose all connections. If your application is based on multitheading of green threads it can handle more connections, but on the other hand it can lose more connections. Tavrida has single thread and therefore it has only one connection at the moment. So, if process dies you lose only one connection.
    4. If you want more performance, just start more processes. It's cheap and easy to use.

Maybe in the future there will occur the implementation of Tavrida with green threads, but not now. Currently we are satisfied with what we have.


* The next thing that differs Tavrida from, for example nameko, it that we don't use callbacks. We believe that request handlers must be as pure as it's possible.
Callbacks are the objects that exist in the process memory during the process live, and therefore they could be modified. When you have complicated logic, big project and large team (especially distributed team) you can't be positive about the modifications of code that are happening in run-time. So, in Tavrida, controllers and handlers are created each time the request comes. Also, the request routing is based on service and handler names, not on the objects in the memory. For example, if you have request handler "service.handler" your AMQP message is be transported to the handler that has the same registered name, even if the real function name differs (say, it's "my_function"). And this handler will be constructed for each request separately, the function objects are created on request receive and destroyed on response sending. It does not exist between calls.
Such approach maximizes your confidence that all of the multiple instances of your service work in the same way and their handlers are absolutely similar.


### Who uses Tavrida?
In Mirantis we use Tavrida on the project, where out system is built on microservice architecture and therefore we need scalable, pure and simple tool for services communication.


### Where can I get Tavrida?
https://github.com/sbunatyan/tavrida


### Who are the authors?
Tavrida is implemented by Sergey Bunatyan and based on the prototype library (called "e1") from Alexey Zasimov.