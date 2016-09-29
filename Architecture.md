For demonstration purposes only, the architecture I will be using for this guide will be relatively simple. There is still lots of setup involved.

![Manticore Simplified Model](https://i.imgsafe.org/d5299526ca.png)

The user connects to a Manticore web app (that's what this project is) through Nginx. The user can then request for a core and hmi through the web app. At this point Manticore uses the local Nomad and Consul client agents to talk to the Nomad and Consul servers to start core and hmi. Eventually Nomad schedules jobs to start them, and when Consul detects the services, Manticore configures Nginx so that the user can access the internal addresses of where core and hmi are. Manticore will send the relevant connection information back. 

Note that since Manticore is designed to be completely distributed, you can have any number of EC2 Instances running nginx and Manticore all accessible through an Amazon ELB. You can also have any number of EC2 Instances running the Nomad and Consul servers since those servers are also designed to communicate across machines.

For those curious, here is the model more suited for serious business.

![Manticore Production Model](https://i.imgsafe.org/d5cc5adbf1.png)



[[Check out how to set up a simple Consul and Nomad cluster next.|Set up the clusters]]