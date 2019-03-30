At times, we see we have a request misfired from some UI. Server has to process that request twice if browser sent the request twice due to multiple clicks. Other than this, there are different scenarios where we do not really want our process run multiple times. This sub-component is for handling such scenarios. This also provides small caching to the results. 

To use the component, you need to add dependency:
<pre>
  group      : com.github.amitkhosla
  artifactId : multi-requests-handler
  version    : 2.0.1
</pre>

# How to use
There are two ways to use this functionality.

## Via Annotation
Annotate your method with [ControlMultiRequest](https://github.com/amitkhosla/trafficController/blob/master/multi-requests-handler/src/main/java/org/ak/trafficController/multiRequests/ControlMultiRequest.java)
Also make sure you add option to let the annotation get loaded. One way to do so can be seen [here](https://github.com/amitkhosla/trafficController/blob/master/multi-requests-handler/src/test/java/org/ak/trafficController/multiRequests/test/Caller.java#L31).



