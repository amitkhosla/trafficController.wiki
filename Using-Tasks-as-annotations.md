To easily use tasks framework and without making much changes, you can control your system by using annotations.
The annotations are handled via Spring AOP. So, we need to use @EnableAspectJAutoProxy and also include all classes present in org.ak

# Dependencies 
<pre>
  group      : com.github.amitkhosla
  artifactId : traffic-controller-annotations
  version    : 1.0.2
</pre> <br>
[traffic-controller-annotation.jar](https://search.maven.org/remotecontent?filepath=com/github/amitkhosla/traffic-controller-annotations/1.0.2/traffic-controller-annotations-1.0.2.jar) <br>
[Dependency to be used in different systems](https://search.maven.org/#artifactdetails|com.github.amitkhosla|traffic-controller-annotations|1.0.2|jar)
# [@Controlled](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-annotations/src/main/java/org/ak/trafficController/annotations/api/Controlled.java)
Controlled annotation can be used on any method. The annotation will throttle usage of the annotated method. this means that tasks are queued and executed by only configured number of consumers.
## Different attributes and how they change the way you use them
### executorName
This denotes the name of executor you want to set. All unique names are used to create new executors.
<br>This is an OPTIONAL attribute. If name is not specified, and also no values specified to consumers, then default Executor is used.
<br>Executor name can contain info about how many consumers are required for each type like name can be <br>
<pre><b>
@Controlled(executorName="5,10")
</b></pre> which means that the executor is needed with 5 normal computational tasks consumers and 10 as slow tasks consumers count. 
<br>The executor name can also contain percentage of current cores count. For example 
<pre><b>
@Controlled(executorName="50%,200%")
</b></pre> will create an executor for a 4 core machine with computational consumers as 2 and 8 as i/o consumers. For 8 core machine it will create 4 consumers as computational and 16 as slow (i/o). <br>
Please note The executor name will super seed any setting done in consumers, if the name itself suggesting then other consumers attributes will not be looked at. <br>
If two methods having Controlled annotation is having same name then same task executor will be used. The names should be exactly same to have them use same settings. Nothing else is tried if for any name a task executor is already used, same will be used for this method.
### maxConsumer
This specifies the maximum number of consumers you would like to use for computational tasks. Behind the scene, there will be exactly same number of consumers will be waiting for tasks. This value is also optional. This is string value and you can pass either a number or percentage or even some method name in same class returning this value.
<pre>
<b>
@Controlled(maxConsumer="5")      // 5 consumers are created
@Controlled(maxConsumer="50%")    // On 4 core machine it will return 2 and for 8 core it will return 4.
@Controlled(maxConsumer="getMaxConsumer" //output of this method when run with calling method will be set.
</b>
</pre>
If not passed, it is treated as 0. (In case where you want to have only slow consumers for this setting).
### maxSlowConsumer
This specifies the maximum number of consumers you would like to use for I/O tasks. Behind the scene, there will be exactly same number of consumers will be waiting for tasks. This value is also optional. This is string value and you can pass either a number or percentage or even some method name in same class returning this value.
<pre>
<b>
@Controlled(maxSlowConsumer="5")      // 5 consumers are created
@Controlled(maxSlowConsumer="50%")    // On 4 core machine it will return 2 and for 8 core it will return 4.
@Controlled(maxSlowConsumer="getMaxConsumer" //output of this method when run with calling method will be set.
</b>
</pre>
If not passed, it is treated as 0. (In case where you want to have only computational consumers for this setting).
### taskType
This parameter specifies if we want the task to be a computational task or a i/o (slow) task. By default value is Normal which means it is a computational task. <br>
To set the calling method run as slow task, we need to configure as:
<pre> <b>
@controlled(taskType=TaskType.SLOW) // TaskType enum will be required to be imported
</b></pre>
### waitTimeInMilliSeconds
This defines the time for which this task execution should be waited for before declaring it not working and throwing exception. 300,000 milliseconds (5 minutes) is default value. We do not want that we keep waiting our caller thread, if there is such requirement to wait for longer time you can increase this value or if you want you can put this value as very minimal. The execution still continues.
<pre> <b>
@controlled(waitTimeInMilliSeconds=100000) 
</b></pre>
# [@Submit](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-annotations/src/main/java/org/ak/trafficController/annotations/api/Submit.java)
Submit should be used where we want to process something in background. The method having annotation will return null as it will be put in tasks queue and will be picked in async.<br>
The configuration is exactly same as discussed in [Controlled](https://github.com/amitkhosla/trafficController/wiki/Using-Tasks-as-annotations#controlled)
# [@Parallel](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-annotations/src/main/java/org/ak/trafficController/annotations/api/Parallel.java)
At many times we have few tasks which can run in parallel and can be joined back by some joining method. This annotation will help in such cases where we will try to run the different methods in parallel.
<pre><b>
//Parallel annotated method
@Parallel
public void processOnObj(MyObject obj) {
     service1.updateFewAttributes(obj);
     service1.updateAnotherFewAttributes(obj);
     service1.updateSomeOtherAttributes(obj);
}

//In Service1
@Controlled
public void updateFewAttributes(obj) {
     // some processing logic
}
@Controlled (taskType=TaskType.slow, maxSlowConsumer="10")
public void updateAnotherFewAttributes(obj) {
     // some processing logic
}
@Controlled (executorName="2,5")
public void updateSomeOtherAttributes(obj) {
     // some processing logic
}
</b>
</pre>
In this example, the three tasks will run in parallel in their own respective pools as specified by their controlled settings. <br>
We can also have a joiner which can join all the methods output, which will be discussed in next section (Joiner).
<br> It has only one configuration available which is to set the time out of the parallel process. Please note the timeout setting in controlled is not used at time when they are running as part of parallel chain. Default value is 1800000 which means 30 seconds.<br>
<b><u>Working</u></b>: A task chain is created. To create task chain, the method is executed. All the controlled and submit annotated methods are added in chain as a parallel task. If any method inside the @Parallel annotated is also an parallel annotated then sub chaining is also done. 
<br>Once the task chain is ready, it is submitted like is done with single task in case of @Controlled annotated.
<br>You can also use @Submit which will be executed as part of the chain.
# [@Join](https://github.com/amitkhosla/trafficController/blob/master/traffic-controller-annotations/src/main/java/org/ak/trafficController/annotations/api/Join.java)
Join task joins the different outputs generated. This method is called with all non null objects values. It may fail if some of your use case return null.
<pre><b>
@Parallel
Integer doCalculateMarksOfStudent(Integer studentId) {
    Integer mathsMarks = service.calculateMathMarks(studentId);
    Integer languageMarks = service.calculateLanguageMarks(studentId);
    Integer gkMarks = service.calculateGKMarks(studentId);
    return service.addMarks(mathsMarks,languageMarks, gkMarks); // the order of the parameters should be exactly same as defined in calling respective methods
}
//Service class
@Controlled
Integer calcualteMathMarks(studentId) {...}

@Controlled
Integer calcualteLanguageMarks(studentId) {...}

@Controlled
Integer calcualteGKMarks(studentId) {...}

@Join
Integer addMarks(Integer mathMarks, Integer languageMarks, Integer gkMarks) { //order should be exactly same as they were called
return mathsMarks+languageMarks+gkMarks;
}
</b></pre>
In above example, calculate methods will run in parallel and join will act as reduce of map reduce.