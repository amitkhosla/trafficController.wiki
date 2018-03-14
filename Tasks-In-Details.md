# Tasks
If we think about how we are currently working, we always think about flows. A flow actually is built with different tasks. Some tasks are executing, some are receiving data, some using data created by previous task and do some operations on this data. Others may try to work on fetching data from Database or some NoSql database and likewise some other might be trying to put as well.<br>
There can be a scope where different tasks can work in parallel, but as we keep working in single flow i.e., a task will follow other, we sometime miss using this optimization.<br>
Sometime we optimize the things by increasing number of threads. But if we add multi threading in single task chain flow, that will mean we will have many threads at a time where we were thinking about only few. For example, If I create 4 threads in a request and one of the logic inside these 4 was also creating 4 thread, so we end up working with 7 threads unintentionally for 1 request. If we have many requests to this flow say 10, we will end up having 70 threads working, which is an overhead.<br>
There are many tasks we usually have, some tasks are computational and others are I/O calls to db/or some file system or some other network call or to some messaging system etc.<br>
# Tasks in single threaded systems like nodejs
If we talk about single threaded systems, there we have different tasks which on completion invoke another task. If we call some method, then also it sometime is added in task queue (depending on different implementations and different features any such system provides).<br>
# How we can benefit from single threaded example?
Single threaded works greatly as they do not have to manage threads. But drawback is we cannot have much computations done on them as any long running task will block way for all.<br>
But in java, we have multi threading available. So if we keep pool for different tasks, like for slow tasks there is a different pool and for computational tasks we have different pool. All tasks share these 2 pools.<br>
We will have an ecosystem where different requests will not be blocked due to single task but also there will be a throttling that at a time we will have only few things working as per the capacity of the system we are deploying our application to. <br>
### With this idea in mind, this framework is designed. It tries to solve this problem.
Further, we can have a look at [how to use](https://github.com/amitkhosla/trafficController/wiki/How-to-use-Tasks)

