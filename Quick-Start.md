
1. Download Agent from [here](https://github.com/nmittal1404/k2pagent/raw/master/k2pagent.zip). 
1. Unzip downloaded agent to any location (say k2p). 
1. Make sure "java -version" command works in your environment and it return version >= 1.8. If required version is not available, then [download](https://java.com/en/download/) and install it. You may have to add path to java bin directory in your PATH env variable if it is not already present.
1. Go to [New Agent](https://kloud2premise.appspot.com/agent/new) to add new agent. Provide any name to the agent example: myAgent. It will generate init keys. 
1. Copy the configurations shown on UI and paste them in config/k2p.properties.
1. Start agent: execute `k2p/bin/k2p start` (use `k2p/bin/k2p.bat start` for windows)

7. Add Task: Open another terminal and execute `k2p/bin/k2p addTask k2p/doc/task.json`. It will create a task with name [myFirstTask](https://kloud2premise.appspot.com/task/list). This task will print the content of agent's bin directory. You can directly create task from the [UI](https://kloud2premise.appspot.com/task/new) as well.

8. Go to [kloud2premise](http://kloud2premise.appspot.com/exec/new?taskName=myFirstTask) and submit this task for execution. You will see a play link to execute the task. You should see the execution result in few seconds. 

You can also submit task using restful API, you can make post request to https://kloud2premise.appspot.com/api/exec/myFirstTask/[Agent Name] using basic authentication (client Id as username and auth key as password). To call API you would need to first call create keys from UI https://kloud2premise.appspot.com/apiclnt/list. Curl example to call the API: "curl --data '' -i -u 564939167453453454:NUG4SC8J4V71m0yGeafdfggf8EqweAv0h2RJQIbKD4= -H 'Accept:application/json' https://kloud2premise.appspot.com/api/exec/myFirstTask/myAgent"

Please visit https://github.com/nmittal1404/k2pagent/wiki for more sample task definition