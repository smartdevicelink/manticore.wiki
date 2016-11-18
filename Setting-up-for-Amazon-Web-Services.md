## Introduction

It would be really nice if this can be set up on AWS because it makes starting new machines really easy and the networking setup is simple. This section assumes you have an account set up and have the ability to launch EC2 instances. Furthermore, you will need a domain that you can use in order to ease the process of routing users to their core and HMI.

I will still only launch one server agent of Consul and Nomad, but you should have 3 or 5 of each in production. The server agents will be on one EC2 instance and the client agents will be on another.


## Setup the EC2 Instance
In case you are unsure of a starting point, here are the following I've used for development:
*  The image I will use is the Amazon Linux AMI
*  Both will have a custom security group with the following inbound rules:
    *  SSH on port 22
    *  Custom TCP on ports 8400, 8500, 8600, 4646-4648, and 8300-8302, and only traffic inside the network can communicate over these ports
    *  Custom TCP on port 3000, and traffic from anywhere can access this port. This is how users access Manticore's web page.
    *  Custom TCP on a port range that the machine does not use. This range will be used to open up ports for TCP connections from the SDL app to core

Most of the ports are for Consul and Nomad to communicate with each other across machines in the same network.

## Start the server agents

Once the two machines have started up SSH into the smaller instance and download the binaries [[here|https://www.consul.io/downloads.html]] and [[here|https://www.nomadproject.io/downloads.html]]. Then, run the consul and nomad server agents. 
```
# Send the stream logs to a file and run the processes in the background.
sudo consul agent -server -data-dir="/tmp/consul" -node=consul-server -bind=<machine's ip> -bootstrap-expect 1 >> /var/log/consul/output.log &

sudo nomad agent -config server.hcl >> /var/log/nomad/output.log &
```

Here's the server.hcl file:
```
log_level = "DEBUG"
data_dir = "/tmp/nomad"
bind_addr = "<ip of host>"
server {
   enabled = true
   bootstrap_expect = 1
}
```

## Start the client agents

SSH into the other machine and set up client agents to connect to the server agents!

```
# Send the stream logs to a file and run the processes in the background.
sudo consul agent -data-dir="/tmp/consul" -node=consul-client-A -bind=<machine's ip> -client=<machine's ip> >> /var/log/consul/output.log &

sudo nomad agent -config client.hcl >> /var/log/nomad/output.log &
```

We need some extra configuration for the Manticore webapp. Manticore is designed to run on just a couple machines. In order to determine which machines to run on, Manticore expects the client agent that is compatible to have a meta tag of "manticore" with the value "true". The core and hmi jobs expect the client agent to have a meta tag of "core". Because we are running everything on one machine this client agent should have both tags.

The client.hcl file:
```
bind_addr="<machine's ip>"
log_level="DEBUG"
data_dir="/tmp/nomad"
consul {
    address="<ip of consul client agent, this machine>:8500"
}
client {
    enabled = true
    servers = ["<ip of consul server agent>:4647"]
    meta {
        "manticore" = true
        "core" = true
    }
}
```

The consul agent needs to join the cluster
```
consul join -rpc-addr=<machine's ip>:8400 <ip of consul server agent>
```

As long as you have Docker installed on the machine then you should be ready to start running jobs as usual.
```
sudo yum install docker
sudo service docker start
```

## Set up HAProxy

HAProxy makes setup very simple. Install HAProxy like so:
```
yum install haproxy
```

You will also need to give ownership of /etc/haproxy/ and the files within it to ec2-user so that when Manticore runs it has write access to that directory

HAProxy needs to be installed on the same machine and Manticore will use sudo to reload HAProxy. Using the sudo command shouldn't be a problem if using an Amazon EC2 instance. Also, you need a domain name that Manticore can use in order to set up custom external urls.

[[Now we are ready to start Manticore|Starting Manticore]]