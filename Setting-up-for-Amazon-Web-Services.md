## Introduction

It would be really nice if this can be set up on AWS because it makes starting new machines really easy and the networking setup is simple. This section assumes you have an account set up and have the ability to launch EC2 instances. Furthermore, you will need a domain that you can use in order to ease the process of routing users to their core and HMI.

I will still only launch one server agent of Consul and Nomad, but you should have 3 or 5 of each in production. The server agents will be on one EC2 instance and the client agents will be on another.


## Setup the EC2 Instance
In case you are unsure of a starting point, here are the following I've used for development:
*  The image I will use is the Amazon Linux AMI
*  Both will have a custom security group with the following inbound rules:
    *  SSH on port 22
    *  Custom TCP on ports 8400, 8500, 8600, 4646-4648, and 8300-8302, and only traffic inside the network can communicate over these ports
    *  Custom TCP on port 3000, and traffic from anywhere can access this port. This is how users access Manticore's web page

Most of the ports are for Consul and Nomad to communicate with each other across machines in the same network.

## Start the server agents

Once the two machines have started up SSH into the smaller instance and download the binaries [[here|https://www.consul.io/intro/index.html]] and [[here|https://www.nomadproject.io/intro/getting-started/running.html]]. Then, run the consul and nomad server agents. 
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

## Set up Nginx

Next, we need Nginx in order to route clients to Manticore's web app and to cores and hmis. Manticore will actually set up Nginx config files for us! All we need to do is to give ownership of /etc/nginx/conf.d to the user running Manticore so that it can write freely to that folder. Also, make sure nginx is installed and running.

```
sudo yum install nginx
sudo chown -R ec2-user:ec2-user /etc/nginx/conf.d
sudo service nginx start
```

[[Now we are ready to start Manticore|Starting Manticore]]