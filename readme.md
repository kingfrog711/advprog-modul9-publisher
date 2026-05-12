# Publisher

## Reflection

### a. How much data does the publisher send to the message broker in one run?

In one run, the publisher sends **5 messages** (events) to the message broker. Each message is a `UserCreatedEventMessage` struct containing two fields: a `user_id` (string) and a `user_name` (string). The five messages have the following data:

1. `{ user_id: "1", user_name: "2406453461-Amir" }`
2. `{ user_id: "2", user_name: "2406453461-Budi" }`
3. `{ user_id: "3", user_name: "2406453461-Cica" }`
4. `{ user_id: "4", user_name: "2406453461-Dira" }`
5. `{ user_id: "5", user_name: "2406453461-Emir" }`

So the publisher sends 5 event messages to the `user_created` queue in a single run.

### b. The URL `amqp://guest:guest@localhost:5672` is the same as in the subscriber — what does that mean?

It means that both the publisher and the subscriber are connecting to the **same message broker** running on the same machine (localhost) on the same port (5672), using the same credentials. The publisher sends messages to the broker, and the subscriber listens and receives messages from the same broker. This is how they communicate indirectly — the publisher does not talk to the subscriber directly. Instead, the broker acts as a middleman, holding the messages in a queue until the subscriber picks them up. This is the core of event-driven architecture using a message broker.

---

## Running RabbitMQ as Message Broker

To run RabbitMQ using Docker, use the following command:

```
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management
```

RabbitMQ will listen on port `5672` for AMQP connections, and the management UI can be accessed at `http://localhost:15672` using username `guest` and password `guest`.

RabbitMQ running screenshot:

![RabbitMQ Running](screenshots/rabbitmq-running.png)

**Note:** After running the command above, the RabbitMQ management dashboard is accessible at `http://localhost:15672`. You can monitor the queues, connections, and message rates from there. The screenshot above shows the RabbitMQ management UI running with no messages yet (before running the publisher or subscriber).

---

## Sending and Processing Event

When the subscriber is running (`cargo run` in the subscriber directory) and we then run the publisher (`cargo run` in the publisher directory), the publisher sends 5 `UserCreatedEventMessage` events to the `user_created` queue on RabbitMQ. The subscriber, which is listening on that queue, immediately receives and processes each event, printing a message like:

```
In 2406453461's Computer. Message received: UserCreatedEventMessage { user_id: "1", user_name: "2406453461-Amir" }
In 2406453461's Computer. Message received: UserCreatedEventMessage { user_id: "2", user_name: "2406453461-Budi" }
...
```

This demonstrates the event-driven flow: the publisher produces events to the broker, and the subscriber consumes them asynchronously.

Console screenshot:

![Console Sending Event](screenshots/console-sending-event.png)

---

## Monitoring Chart Based on Publisher

When you run the publisher several times while the RabbitMQ management UI is open, you can see spikes on the "Message rates" chart. Each time the publisher runs, it sends 5 messages, which causes a brief spike in the Publish rate on the chart. Once the subscriber processes the messages, the queue goes back to 0 and the spike drops down.

The spike represents the burst of 5 messages being published at once. The RabbitMQ broker buffers these in the queue, and the subscriber drains the queue as it processes each one. This is a good visualization of how asynchronous event-driven systems handle bursts of messages gracefully without dropping them.

RabbitMQ chart screenshot:

![Monitoring Chart](screenshots/monitoring-chart.png)
