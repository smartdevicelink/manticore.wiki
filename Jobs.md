## Introduction

Nomad schedules jobs. It does this by being fed job files. Job files are composed of many groups, where each group can have many tasks, and each task has a service. Tasks in the same group will be scheduled on the same machine. You can also duplicate the same group in order to have many of the same kind of task. A task is where we specify which Docker image we want to run.

These job files can get _really_ large, especially with Manticore. That's why this project relies on the help of the npm module nomad-helper, which I may have created for the purpose of this project. You can see how it works inside the controller.js file.

Because we are running this under Nomad, Nomad actually passes in some helpful environment variables to our container once it starts up. You can see the full list of variables it passes [[here|https://www.nomadproject.io/docs/jobspec/interpreted.html]], but we only need stuff like the IP of the host machine in order to contact the local agents. 

**Note: You need to have Docker installed on the machine with the client agents in order to schedule Docker jobs**

Now you should try running the job file. It's in the root directory of this project. The image is already on the Docker hub as crokita/manticore-job-creator, but you could also build your own image using this Dockerfile and then pushing it to your own account. Either way, make sure an image for this project exists and then run job-creator.nomad at the root directory of this project as a job using the following command:

```nomad run -address=http://<ip>:4646 job-creator.nomad```

If you run ```nomad status -address=http://<ip>:4646 job-creator``` you should see an allocation created for the job either pending, because it's pulling the image from the Docker registry, or running, indicating that the service is ready. There is just one service, and it's an HTTP service waiting for requests from clients to send it information about what kind of core and hmi should be run! 

If you want to see what port and what IP address you need to use in order to communicate with it, you can either use the Consul UI or HTTP API to find the service for you, or type the following:   
```nomad alloc-status -address=http://<ip>:4646 <allocation ID>```  
The allocation ID is the ID you see on the far left when you run  
```nomad status -address=http://<ip>:4646 job-creator```

There are a few endpoints you can use, but right now the only one worth mentioning is the endpoint that starts making a core and hmi.
You need to send a POST request to that address with the right information to start it. Check [[here|https://github.com/smartdevicelink/manticore/blob/master/docs/API/index.md]] for more information.

If you want to stop the job-creator job then run ```nomad stop -address=http://<ip>:4646 job-creator```

[[It's now time to learn how to get this system set up on Amazon Web Services|Setting up for Amazon Web Services]]