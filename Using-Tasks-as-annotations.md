To easily use tasks framework and without making much changes, you can control your system by using annotations.
The annotations are handled via Spring AOP. So, we need to use @EnableAspectJAutoProxy and also include all classes present in org.ak

# Dependencies 
<pre>
  group      : com.github.amitkhosla
  artifactId : traffic-controller-core
  version    : 1.0.1
</pre> <br>
[traffic-controller-annotation.jar](https://search.maven.org/remotecontent?filepath=com/github/amitkhosla/traffic-controller-annotations/1.0.1/traffic-controller-annotations-1.0.1.jar) <br>
# [@Controlled](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-annotations/src/main/java/org/ak/trafficController/annotations/api/Controlled.java)
Controlled annotation can be used on any method. The annotation will throttle usage of the annotated method. this means that tasks are queued and executed by only configured number of consumers.
## Different attributes and how they change the way you use them
### executorName
This denotes the name of executor you want to set. All unique names are used to create new executors.
<br>This is an OPTIONAL attribute. If name is not specified, and also no values specified to consumers, then default Executor is used.
<br>Executor name can contain info about how many consumers are required for each type like name can be **5,10** which means that the executor is needed with 5 normal computational tasks consumers and 10 as slow tasks consumers count.


