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
Controlled annotation can be used on any method. The annotation will throttle usage of the annotated method.