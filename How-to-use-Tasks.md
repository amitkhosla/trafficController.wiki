# How to use tasks controller framework
To use task controller framework, we first need to make our-self comfortable treating bigger flow as set of tasks. <br>

## Using via java APIs
### Dependencies
<textarea>
 <dependency>
   <groupId>com.github.amitkhosla</groupId>
   <artifactId>traffic-controller-core</artifactId>
   <version>1.0.0</version>
 </dependency></code>
</textarea>
[traffic controller core](https://search.maven.org/remotecontent?filepath=com/github/amitkhosla/traffic-controller-core/1.0.0/traffic-controller-core-1.0.0.jar)
### Starting point
Entry point to start using is [Task Executor](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-core/src/main/java/org/ak/trafficController/TaskExecutor.java)
`TaskExecutor.getInstance().of(()->System.out.println("MyFirstTask executed")).start();`

