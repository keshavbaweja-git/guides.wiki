### Messaging Entities
- Producer
- Exchange
  - Producer sends message to an Exchange, which routes the message to appropriate queue based on Bindings.
- Bindings
- Consumer


***

### Exchange Types
- `direct`
- `topic`
  - Broadcasts all the messages it receives to all the queues it knows.
- `headers`
- `fanout`
- `default` (unnamed)
  - Routes the message received to the queue named equal to the name specified in `routing_key` by Publisher.

***

### Work Queue/Task Queue
- Avoid waiting for a time-consuming task.
- Schedule the task for asynchronous execution.
- Encapsulate the task as a message and send to a queue (work queue)
- A worker process consumes the message from the queue and dequeues only after successful task completion
