In memory queues, as name suggests, are queues which can be used to store data in current JVM and consumers are waiting for the message and whenever message arrives one of the consumer can jump on the message and start processing.
There are different classes which can be used which will be discussed below.
<br> Any implementation works on simple design that there will be a ConcurrentLinkedQueue which will keep data. We can register direct consumer which means if queue is of type Person, then consumer will also consumer Person. And we can add batch consumer using registerBatchConsumer which will work on List<Person> if queue is of type Person. <br>
The batch size property lets configure the maximum number of person that this batch consumer can work upon.<br>
## Design of queues.
On registering, any consumer start processing / waiting for notification. Any message added to queue (single or all from collection) notifies the registered consumers. Consumers run in their separate thread having logic to keep waiting/processing till they are not called for unregistered or queue is not shutdown. <br>
While processing, an item from queue is popped out and is processed. This repeats till there is anything present in queue. Once queue is empty, the consumer goes to waiting state, again waiting for notifiaction.
<br>In case of batch consumer, item is added to a list and next one is popped till queue is empty of list size is less than batch size. This list is then passed to the batch consumer.
<br> All registered consumers tries to process any data present in queue concurrently without interrupting other.

# Different classes to use In memory queues.
As per the need one can use any type of in memory queue.
## [GenericInMemoryQueue](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/GenericInMemoryQueue.java)
This is generic type of queue. We can attach different consumers to it. It accepts 