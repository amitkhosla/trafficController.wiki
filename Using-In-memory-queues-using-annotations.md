To use Queues and consumers, one can easily use annotations provided in in-memory-queue-annotations.
# Dependency
[In memory queue annotations](https://search.maven.org/#artifactdetails|com.github.amitkhosla|in-memory-queue-annotations|1.0.2|jar) has different ways we can use (be it with gradle, maven or any such system).
<br>
There are two annotations which are needed to be used.
# [@Queued](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue-annotations/src/main/java/org/ak/trafficController/messaging/annotations/Queued.java)
Any method annotated with this class post execution will add output to the queue specified. Different attributes are
## name
If passed, a queue will be created with the name passed. <br>
If name is not passed, output of the annotated method is used to create name. Output's class name is used to create the output.
## itemInCollection
If passed, it is considered that a collection is passed and all items needs to be put in queue.
## consumerClass
Class having consumer logic. 
## consumerMethod
Method having consumer logic.
## listConsumer
Is the consumer a batch consumer?
<br>
<pre><b>
@Queued //as name not given a queue for Long will be created
public Long processNumber(String number) {
 ...
}
@Queued(name="someName") //Queue with name "someName" will be created
public Long processNumber(String number) {
 ...
}

@Queued(name="someName", consumerClass="com.xyz.XYZ", consumerMethod="doSomething") 
// consumer will be tried to register by finding spring bean for class "com.xyz.XYZ" and method "doSomething" will be considered as consumer
public Long processNumber(String number) {
 ...
}</b></pre><br>
# [@Consumer](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue-annotations/src/main/java/org/ak/trafficController/messaging/annotations/Consumer.java)
Consumer annotated method act as consumer of a queue. If the method is called directly, it will register consumer. If while adding data to queue, i.e., while calling @Queued annotated method which is having consumer class and method pointing to consumer, settings will be taken form consumer.<br>
Different settings given in the class are used to set dynamic settings or other settings like setting name etc. Few of them are covered here.
## name
If passed, consumer is linked to queue with name provided, else, the name is picked as class of parameter of this method.
## numberOfConsumers
Number of consumers having logic defined in annotated method, we want to create.
## dynmicSettings
If set as true, consumer can be configured with different attributes like <i>maxConsumers</i>, <i>minConsumers</i> etc. This can be mapped with [DynamicSettings](https://github.com/amitkhosla/trafficController/blob/master/in-memory-queue/src/main/java/org/ak/trafficController/messaging/mem/DynamicSettings.java).