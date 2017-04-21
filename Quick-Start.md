1. Download Agent [here](https://github.com/nmittal1404/k2pagent/raw/master/k2pagent.zip)
1. Unzip downloaded agent to any location (say k2p). 
1. Make sure `java -version` command works in your environment and it return `version >= 1.8`. If required version is not available, then [download](https://java.com/en/download/) and install it. You may have to add path to java bin directory in your `PATH` if it is not already present.
1. Go to [Add New Agent](https://kloud2premise.appspot.com/agent/new) page to add new agent.
1. Copy the configurations shown on UI and paste them in `k2p/config/k2p.properties`.
1. Start agent: `bin/k2p start` (use `bin/k2p.bat start` for windows)
1. Add Task: Open another terminal and execute `k2p/bin/k2p addTask k2p/doc/task.json`. It will create a task with name [myFirstTask](https://kloud2premise.appspot.com/task/list). This task will print the content of agent's bin directory. You can directly create task from the [UI](https://kloud2premise.appspot.com/task/new) as well.
1. Execute Task: Go to [UI](http://kloud2premise.appspot.com/exec/new?taskName=myFirstTask) and submit this task for execution. You should see the execution result in few seconds. 

You can also submit task using restful API, you can make `post request` to `https://kloud2premise.appspot.com/api/exec/myFirstTask/[Agent Name]` using `basic authentication` (client Id as username and auth key as password). To call API you would need to first generate auth keys from [UI]( https://kloud2premise.appspot.com/apiclnt/list). 

Curl example to call the API: "curl --data '' -i -u 564939167453453454:NUG4SC8J4V71m0yGeafdfggf8EqweAv0h2RJQIbKD4= -H 'Accept:application/json' https://kloud2premise.appspot.com/api/exec/myFirstTask/myAgent"

Please visit https://github.com/nmittal1404/k2pagent/wiki for more sample task definition