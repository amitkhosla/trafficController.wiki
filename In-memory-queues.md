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
This is generic type of queue. We can attach different consumers to it. All consumers will try to process on the data in queue. So, using this queue different consumers can process differently.<br>
### clear(Consumer<Queue<T>>... cleaners) method
This method is designed to clear all the messages in the queue and consumers can consume these messages and say persist in database. This will also help us to extend it to move this data to some db or file system in case there are so many messages that can be handled. 
## [InMemoryQueue](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/InMemoryQueue.java)
This is enhanced version of GenericInMemoryQueue, or we can say it is wrapper around GenericInMemoryQueue. We can add a direct consumer and a batch consumer and we can specify how many instances of consumers (either type) is needed. <br>
Any update in consumer logic will clean all earlier same type consumers and will create new consumers with new logic.

## [DynamicSettings](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/DynamicSettings.java)
This is designed to be used with some InMemoryQueueManager and Some tuner which can add dynamic nature to this. This nature queue's consumer count will increase or decrease as per number of messages in the queue. The tuner keeps a watch after every few seconds and increase or decrease the number of consumers. This class also handles any threshold limit which will make queue consider that even we have so many consumers we are not able to process messages fast enough and soon there can be case of Out of memory. Thus, it will start behaving based on configuration, it can stop accepting messages or can start throwing messages or even can clear messages.
## [MultiplexInMemoryQueueManager](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/MultiplexInMemoryQueueManager.java)
There may be a requirement that we want to use single queue for multiple reasons. Multiple producers of different type and consumers of different type can be attached to single queue.<br>
This class has a little different way to add messaging and consumers to handle above scenario. All the logical queues are handled via a key. Key will define which consumer will be picking the data.
<br> To register or to add any item we need to pass this unique key. Data added for given key will be processed by the consumer attached for same key.<br>
## [InMemoryQueueManager](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/InMemoryQueueManager.java)
As name suggests, this class helps in managing different queues. To register any queue we need to define the queue by giving a unique name and (data to be added or consumer to listen this queue).
<br> This class has various methods that take queue name and based on that you can control properties of queue or add dynamic nature.
<br>Some of the methods are as follow:
### <T> void initialize(String queueName, Consumer<T> consumer, int numberOfConsumers)
This method initialize a queue if not already present and attach consumer with the number of instance required.
### <T> void initializeForBatch(String queueName, Consumer<List<T>> consumer, int numberOfConsumers)
This method initialize a queue if not already present and attach batch consumer.
### <T> boolean addAndRegisterIfRequired(String queueName, T item)
This method initialize a queue if not already present and add the passed item to it.
### <T> boolean addAndRegisterIfRequiredForCollection(String queueName, Collection<T> item)
This method initialize a queue if not already present and add all items in collection to it.
### Other methods
There are other methods like getters and setters of (direct/batch) consumer size, setting batch size, adding dynamic nature. Dynamic nature method returns object of dynamic nature which can be processed further.<br>
## [InMemoryQueueTuner](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/InMemoryQueueTuner.java)
This class is responsible to perform the magic of adding dynamic nature to a queue using dynamic setting. The class runs a thread which try to tune all attached managers and dynamic settings after every configured time.
# Logic behind Dynamic settings
For dynamic settings enabled queue which are getting monitored by some tuner, will keep having look at the message count. As soon as the message count is increased to value set in property <i>highLimitWhenToIncreaseConsumer</i>, it is tried to increase the number of consumer. As consumer increases the consumption rate increases thus the messages count reduces. Once it reduces to value set in property <i>lowLimitWhenToDecreseConsumer</i>, a consumer count will be tried to get reduced.<br>
<u><b>Increase flow</b></u><br>
If even after increasing consumer the messages remain more than the <i>highLimitWhenToIncreaseConsumer</i> mark, we keep on increasing consumer on every check, till it has reached maximum to <i>maxDirectConsumer</i> or <i>maxBatchConsumer</i>. If even after increasing consumers count to it maximum, the messages are increasing and reach to level <i>thresholdWhenNoMoreItemsShouldBeHandled</i>, it is considered that now it is highly unlikely to get back to normal shape, so based on configuration following happens.
1. While trying to add, if it is conifgured to <i>shouldThrowExceptionWhenThresholdAtAdd</i>, an exception is thrown.
2. Else if <i>shouldStopAddingAtThreshold</i> is set, <i>shouldRetrySenderTillThresholdNotRecovered</i> is set to false i.e., retries not enabled, message is not added and returned as false.
3. If <i>shouldRetrySenderTillThresholdNotRecovered</i> is set to true, for given <i>numberOfRetriesToWait</i>, it is retried after every <i>waitForRetryThresholdLimit</i> milliseconds.
4. If post retries, the threshold limit is reduced, the data is added to queue.
5. Else, if <i>shouldThrowExceptionPostRetry</i> is set, exception is raised.
6. Otherwise, item is not added to queue and caller is returned false indicating that data was not added.
<br>
<u><b>Reduce flow</b></u><br>
As the number of consumers reduces, and we reach to a limit <i>lowLimitWhenToDecreseConsumer</i>, the consumers are reduced till <i>minDirectConsumer</i> or <i>minBatchConsumer</i>.<br><br>
<u><b>Clear flow</b></u>
In parallel, where we keep trying increasing consumers while load is high, if threshold(<b><i>thresholdWhenNoMoreItemsShouldBeHandled</i></b>) is reached and <b><i>shouldClearQueueAtThreshold</i></b> is set, all cleaners (if any) registered will be given all the data present in queue. The concurrent linked queue itself is passed to cleaners to retrieve the data. If there are more than one cleaners attached, consumer should iterate over the data and not remove which is advisable in single attached cleaner.<br>
<br>
For using annotations, please visit <a href="https://github.com/amitkhosla/trafficController/wiki/Using-In-memory-queues-using-annotations">here</a>
