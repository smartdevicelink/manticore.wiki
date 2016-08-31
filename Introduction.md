Welcome to the wiki for Manticore. 

If you are interested in achieving any of the following then setting up this project is for you:
  * You want to automatically set up and install sdl core and an hmi
  * You want to run a lot of these cores and hmis across many machines
  * You are expecting many people to want to have access to core and hmi at the same time
  * You want to host this on your machines

This project is still very newly created and so the functionality is not quite there yet.  
More updates are expected soon.

There is still much to learn if you are new to orchestration, schedulers and service discovery.  
Let's begin.


There are several problems in managing many applications that can talk to each other. The applications in our case are sdl core and any hmi that connects to core. We basically need the following:
  * A scheduler, which is responsible for running and managing applications on multiple machines
  * Service discovery, which is responsible for detecting and informing other services of these applications
  * A key value store that helps the service discovery program store information about the apps it detects

These types of programs are extremely difficult to write, which is why Manticore relies on two other programs.  
These programs are Nomad (scheduler) and Consul (service discovery and key value store). They are powerful when combined and allow the possibility of cores and hmis communicating. However, there is still plenty of work to set them up and extra code necessary.

[[Check out how to set up a simple Consul and Nomad cluster next.|Set up the clusters]]