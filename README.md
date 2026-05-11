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

## Monitoring Chart Based on Publisher
![RabbitMQ Dashboard Chart](./images/monitoring-chart.png)
