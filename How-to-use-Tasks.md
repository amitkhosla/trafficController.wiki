# How to use tasks controller framework
To use task controller framework, we first need to make our-self comfortable treating bigger flow as set of tasks. <br>

## Using via java APIs
### Dependencies
<pre>
  group      : com.github.amitkhosla</groupId>
  artifactId : traffic-controller-core</artifactId>
  version    : 1.0.0
</pre>
[traffic controller core](https://search.maven.org/remotecontent?filepath=com/github/amitkhosla/traffic-controller-core/1.0.0/traffic-controller-core-1.0.0.jar)
### Starting point
Entry point to start using is [Task Executor](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-core/src/main/java/org/ak/trafficController/TaskExecutor.java) <br><br>
<pre><b>TaskExecutor.getInstance().of(()->System.out.println("MyFirstTask executed")).start();</b></pre> <br><br>
In above example, we took default instance of task executor and using it we created an executable task. Let us try to print one more thing to understand how to add a task. <br>
<pre> <b> TaskExecutor.getInstance().of(()->System.out.println("MyFirstTask executed"))
                             .then(()->Systm.out.println("It completed successfully"))
                             .start();
</b></pre>

