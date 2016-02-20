Communicator is an internal implmentation based on exist message oriented middleware, used to send internal messages between mithqtt nodes (broker and http), and provided a mechanism to consume mqtt messages from outside application. Communicator used a pluggable design, currently we provide [Hazelcast](http://hazelcast.org/) [RabbitMQ](http://www.rabbitmq.com/) [Kafka](http://kafka.apache.org/) based implementation, but you can also write your own implementation.

### How to choose communicator implementation
Basically you choose the communicator implementation based on its underlying features. If you already use one of MOM (eg. RabbitMQ) in your architecture, it would be a good idea to use the communicator based on it. We will go briefly each implementation below, but we suggest reading MOM's official docuements.

### Hazelcast Communicator Setup
[Hazelcast](http://hazelcast.org/) is not really a MOM, the official called itself as in-memory data grid, and offers lots of features. Mithqtt communicator only use small part ot it, although hazelcast provides Topic and Queue out of box, we use the [RingBuffer](http://docs.hazelcast.org/docs/latest/manual/html-single/index.html#ringbuffer) to implement communicator. The reason we choose RingBuffer over Topic and Queue is, we want to give more control to user application on howto read MQTT messages. From a RingBuffer, hazelcast clients can read message in a fan-out way or a round-robin way or combined.

**Advantage:** Hazelcast communicator is the default communicator implementation, because it is easily to setup so we can give user a quick start.

**Disadvantage:** Hazelcast communicator reads the RingBuffer from the last position when starts, we doing this to prevent duplicated messages sent after system failure, if broker or http node goes down, messages send through communicator may lost, but still saved as in-flight messages and will be re-send as MQTT specification. However if you use the **HazelcastApplicationCommunicator** we provided for user application and your application goes down, you are likeliy lost some messages forever. You can overcome this by writing your own application communicator.
