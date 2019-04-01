At times, we see we have a request misfired from some UI. Server has to process that request twice if browser sent the request twice due to multiple clicks. At times, out of 100 requests, we have 5-10 requests trying to retrieve the same data. Also, in case of list operations, we often have multiple requests finding some records in common. Other than this, there are different scenarios where we do not really want our process run multiple times. This sub-component is for handling such scenarios. This also provides small caching to the results.

To use the component, you need to add dependency:
<pre>
  group      : com.github.amitkhosla
  artifactId : multi-requests-handler
  version    : 2.0.1
</pre>

https://search.maven.org/artifact/com.github.amitkhosla/multi-requests-handler/2.0.1/jar tells about all languages usage.

# How to use
There are two ways to use this functionality.

## Via Annotation
Annotate your method with [ControlMultiRequest](https://github.com/amitkhosla/trafficController/blob/master/multi-requests-handler/src/main/java/org/ak/trafficController/multiRequests/ControlMultiRequest.java)
Also make sure you add option to let the annotation get loaded. One way to do so can be seen [here](https://github.com/amitkhosla/trafficController/blob/master/multi-requests-handler/src/test/java/org/ak/trafficController/multiRequests/test/Caller.java#L31).

<pre>
@ControlMultiRequest
public int process(int input) {
    SomeDTO dto = service.transform(input);
    ResultFromDB rdb = repository.find(input);
    return someMergeOperation(dto, rdb);
}
</pre>

The above will automatically take care of different inputs. 
<br>
Let us further know about the different attributes and how it can be useful.
### uniqueName
This represents the name you want to give to the process. This should be unique for a process. Mostly, you do not really need to pass the value. Passing the value will though save some CPU cycle to prepare a unique name using method signature.<br>
If you want multiple processes having same inputs and want one's result are reused or only one works, we can put this name on these methods.<br>
The params are also considered to generate the name. In case of list request, params are not considered.
### shouldWait
This means if we pass it as false, we are saying that if another process has already started this, current process will just return. For example this is async method call. So, it is no use to keep waiting for the other request get completed. Other thread must be doing something on this. The output will be null for this.
### shouldConsiderPartial
This is when we have a list of records. First param is treated as list. We try to find if the process is already ran and not expired till now then we don't run for those records. Also, for few records which are being run by other, we do not run them and keep waiting for other processes. Rest all are run.
### reusePreviousRunResult
This is the expiration time in seconds till when we can reuse the earlier ran result. By default value is 1 second.
### numberOfRetries
This is if you want to retry the process in case of failure. The given number of retries are tried post running in case of exception. Default value is 0 which suggest we are not looking to retry.
### retryInterval
In case of exception should we wait for some time. This is milliseconds time to wait for next retry.
<br><br>
An example of using annotation for lists
<pre>
@ControlMultiRequest(shouldConsiderPartial=true)
public Map<Integer, MyDTO> process(List<Integer> input) {
    List<SomeDTO> dto = service.transform(input);
    ResultFromDB rdb = repository.find(input);
    return someMergeOperation(dto, rdb);
}
</pre>