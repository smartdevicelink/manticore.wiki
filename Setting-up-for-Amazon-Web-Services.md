## Introduction

It would be really nice if this can be set up on AWS because it makes starting new machines really easy and the networking setup is simple. This section assumes you have an account set up and have the ability to launch EC2 instances.

I will still only launch one server agent of Consul and Nomad, but you should have 3 or 5 of each in production. The server agents will be on one EC2 instance and the client agents will be on another.

## Setup the EC2 Instance
In case you are unsure of a starting point, here are the following I've used for development:
*  The image I will use is the Amazon Linux AMI.
*  I'll use the t2.micro for the one with the server agents and the t2.medium for the one with the client agents
*  8 GB storage for server agent machine and 12 GB storage for client agent machine
*  Both will have a custom security group with the following inbound rules:
    *  SSH on port 22
    *  Custom TCP on ports 8400, 8500, 8600, 4646-4648, 8300-8302

The ports exposed are for consul and nomad to communicate with each other across machines in the same network.
It's important they are part of the same security group so that communication can happen. Also, make sure that nobody outside the network can interact with Consul and Nomad, except for you when you need to SSH into the machines.

## Start the server agents

Once the two machines have started up SSH into the smaller instance and run the consul and nomad server agents. 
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

SSH into the larger machine and set up client agents to connect to the server agents!

```
# Send the stream logs to a file and run the processes in the background.
sudo consul agent -data-dir="/tmp/consul" -node=consul-client-A -bind=<machine's ip> -client=<machine's ip> >> /var/log/consul/output.log &

sudo nomad agent -config client.hcl >> /var/log/nomad/output.log &
```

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