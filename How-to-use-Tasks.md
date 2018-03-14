# How to use tasks controller framework
To use task controller framework, we first need to make our-self comfortable treating bigger flow as set of tasks. <br>

# Using via java APIs
### Dependencies
<pre>
  group      : com.github.amitkhosla</groupId>
  artifactId : traffic-controller-core</artifactId>
  version    : 1.0.2
</pre>
[traffic controller core](https://search.maven.org/remotecontent?filepath=com/github/amitkhosla/traffic-controller-core/1.0.2/traffic-controller-core-1.0.2.jar)
### Starting point
Entry point to start using is [Task Executor](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-core/src/main/java/org/ak/trafficController/TaskExecutor.java) <br>
## Start vs Submit
Any task chain will be be submitted to executor via either of start or submit methods. 
1. Start Method makes calling thread wait for specified time while submitting the task chain (i.e., first thread) to executor.
2. Submit method is used to run things in background and we do not want caller thread to wait.
## Examples
### My first task
<pre><b>TaskExecutor.getInstance().of(()->System.out.println("MyFirstTask executed")).start();</b></pre> <br><br>
In above example, we took default instance of task executor and using it we created an executable task. Let us try to print one more thing to understand how to add a task. 
### Making task chain
<pre> <b> 
TaskExecutor.getInstance()
              .of(()->System.out.println("MyFirstTask executed"))
              .then(()->System.out.println("It completed successfully"))
              .start();
</b></pre>
### Tasks handling to process data
Now lets take an example, we have some data and we want to start processing with it.
<pre> <b> 
TaskExecutor
   .getInstance()
     .of(()->data) //supplier of data
     .thenConsume(t->System.out.println("It completed successfully and returned" + t))
     .start();
</b></pre>
### Consuming data produced by another task post transforming in another task
Instead of using consumer, a function can also be applied like this :
<pre> <b> 
TaskExecutor
   .getInstance()
     .of(()->data) //supplier of data
     .then(t->t*2) //multiply with 2
     .thenConsume(t->System.out.println("It completed successfully and returned" + t))
     .start();
</b></pre>
### Slow tasks processing
Instead of using normal methods, a slow method can also be applied like this :
<pre> <b> 
TaskExecutor
   .getTaskExecutorWithDefinedNumberOfConsumers(2,4)
   //get a new taskexecutor having computational pool of 2 size and 4 for io
     .of(()->data) //supplier of data
     .then(t->t*2) //multiply with 2
     .thenConsumeSlow(t->System.out.println("It completed successfully and returned" + t))
      //above will be processed in slow pool or IO pool
     .start();
</b></pre>
### Parallel processing
<pre> <b> 
TaskExecutor
 .getInstance()
   .of(()-> daoService1.getDataTypeService(id))
   .thenConsumeMultiple(
      d->daoService2.consume(d.getStringVal1()),
      d->daoService3.consume(d.getOtherVal2())
    ).start();
</b></pre>
### Parallel processing Fork and join kind (map reduce)
<pre> <b> 
TaskExecutor
 .getInstance()
   .of(()-> daoService1.getDataSome())
   .thenParallel(()->Data1, ()->Data2..) 
    //all suppliers will be run in parallel (depending upon number of threads available)
   .join(list->getDataFromList(list))
   //On running, a list of data is ready to be consumed.
   .start();
</b></pre>

# Using tasks as annotations
To use tasks as annotations, please visit [here](https://github.com/amitkhosla/trafficController/wiki/Using-Tasks-as-annotations)