**[IN PROGRESS][IN PROGRESS][IN PROGRESS][IN PROGRESS][IN PROGRESS]**


# On the use of messaging services (i.e. [RabbitMQ](https://www.rabbitmq.com/))

- Authors: Federico Stagni, Zoltan Mathe, Wojciech Ian Kremzien, ...

Messaging systems like RabbitMQ can be useful for performing several tasks in DIRAC. This RFC is created for discussing use cases, and for integration within the DIRAC framework.



## Use cases

### Transformation system
RFC 21 on the [Evolution of Transformation System](https://github.com/DIRACGrid/DIRAC/wiki/Transformation-System-evolution) already gives an example of a possible use case. The idea is to achieve data driven through usage of MQ like RabbitMQ. Details are in the RFC.

### Monitoring
RabbitMQ is the market's leader when coming to interactions with monitoring tools. 

### Pilots logging
DIRAC does not provide, at the moment, a pilots logging system. Authors think that such system could be provided using a message queuing system. RabbitMQ appears to be the most suitable candidate.

### Executors
Executors work in a similar fashion to MQ systems. It should be studied if MQs can do the same job, but better.



## Integration with DIRAC

From now on, we use RabbitMQ's jargon, and we consider specifically the case of integration of RabbitMQ within the DIRAC framework.

RabbitMQ has a server and a client part. The server part is host of the queues, the client part is for sending (RMQ Producers) and receiving (RMQ Consumers) messages to the queues inside the servers. Accessing queues can be assimilated to accessing databases (or, better, accessing services that expose database functionalities). RMQ producers are clients, while RMQ Consumers can be considered, in DIRAC jargon, like any other DIRAC component (e.g. like agents, or better like executors).

### Accessing RMQ queues within DIRAC

#### The CS

The CS can be used for storing access info to RMQ queues. The following locations are advised:

  `/DIRAC/Systems/[System]/[Setup]/MessageQueueing/[QueueName]/User
  /DIRAC/Systems/[System]/[Setup]/MessageQueueing/[QueueName]/Host
  /DIRAC/Systems/[System]/[Setup]/MessageQueueing/[QueueName]/...`

And

  `/LocalInstallation/MessageQueueing/Password`

On the local cfg where DIRAC is running.

These locations are mimicking the locations that we use today for MySQL DBs and we believe that they can be enough on a first approximation.


### RMQ consumers as DIRAC components

RMQ consumers can be run with runsv. 