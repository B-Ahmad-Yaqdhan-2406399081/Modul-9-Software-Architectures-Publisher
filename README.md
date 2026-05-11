# Module 9: Publisher

## Understanding Publisher and Message Broker

### How much data your publisher program will send to the message broker in one run?
In the provided publisher program, it will send exactly 5 event messages to the message broker during a single execution (one `cargo run`). This is clearly visible in the `main` function of the source code, where the `p.publish_event(...)` method is called 5 consecutive times. Each call constructs and sends a new `UserCreatedEventMessage` containing a unique user ID ranging from "1" to "5" along with their respective names.

### The url of: "amqp://guest:guest@localhost:5672" is the same as in the subscriber program, what does it mean?
The fact that both programs use the exact same connection URL means that both the publisher and the subscriber are connecting to the exact same message broker ecosystem and instance. The publisher requires access to this address so it can push / publish the generated event data into the specific queue hosted by the broker. Conversely, the subscriber must listen on this identical address to successfully consume and process the messages that the publisher just placed there. The RabbitMQ broker acts as the central intermediary, facilitating their asynchronous communication at this specific network location.

## Running RabbitMQ as Message Broker
![RabbitMQ Process](./images/running-rabbitmq.png)

## Sending and Processing Event
![Console](./images/send-process-event.png)

When both programs are running, we can observe asynchronous, event-driven communication in action. Executing the publisher using `cargo run` initializes the event data and fires 5 consecutive messages to the RabbitMQ service over the AMQP protocol. As soon as these messages are deposited into the `user_created` queue within RabbitMQ, the message broker instantly routes and pushes them to the subscriber application, which is already active and in listening mode. This behavior is proven by the subscriber's console, which in real-time prints out the message payloads (displaying the user IDs and names) in the exact order they were emitted by the publisher, all without the two applications ever being directly connected or aware of each other's network IP.

## Monitoring Chart Based on Publisher
![RabbitMQ Dashboard Chart](./images/monitoring-chart.png)

The distinct spikes visible on the "Message rates" chart in the RabbitMQ Management UI are directly correlated to the manual execution of the publisher program. This specific chart visualizes the volume of messages successfully published per second. Because I am not running the publisher continuously in a loop, but rather manually executing `cargo run` at specific intervals, it generates a sudden burst of 5 messages in just a fraction of a second. The RabbitMQ monitoring system registers this rapid, instantaneous influx of data as a sharp spike (forming the peak of the triangle on the graph), which then immediately plummets back to zero once all 5 messages are dispatched. A brand new spike will only form the next time I execute the `cargo run` command.
