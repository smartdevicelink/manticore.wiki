## Introduction

It would be really nice if this can be set up on AWS because it makes starting new machines really easy and the networking setup is simple. This section assumes you have an account set up and have the ability to launch EC2 instances. Furthermore, you will need a domain that you can use in order to ease the process of routing users to their core and HMI.

I will still only launch one server agent of Consul and Nomad, but you should have 3 or 5 of each in production. The server agents will be on one EC2 instance and the client agents will be on another.


## Setup the EC2 Instance
In case you are unsure of a starting point, here are the following I've used for development:
*  The image I will use is the Amazon Linux AMI
*  Both will have a custom security group with the following inbound rules:
    *  SSH on port 22
    *  Custom TCP on ports 8400, 8500, 8600, 4646-4648, and 8300-8302, and only traffic inside the network can communicate over these ports
    *  Custom TCP on port 3000 and 3001, and traffic from anywhere can access this port. This is how users access Manticore's web page and SDL connect their app through TCP.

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

This may be the most confusing part of the process. We need Nginx in order to route clients to Manticore's web app and to cores and hmis. Unfortunately, we cannot just install Nginx normally because TCP proxying is not enabled in the free version of Nginx by default. This means we need to build Nginx with TCP proxying enabled. The problem is if we build and install Nginx on our own then we don't get the nice setup with yum installing nginx for us where service scripts are set up so we can simply type ```sudo service nginx reload``` to reload configuration files. In order to get what we want, we will first install nginx through yum, and then replace the nginx binary with our custom-built version. The script below will take care of the majority of this process for you.
```
#run me as sudo please!
#script partially from https://deepstream.io/tutorials/integrations/other-nginx/other-nginx.html
#install gcc to compile nginx, and patch to add the nginx module's patch file contents to nginx
yum update
yum install gcc
yum install patch
yum install git
yum install nginx

#use a directory to store the downloads and delete later
mkdir nginx-tmp
cd nginx-tmp

#download the module for tcp proxying and nginx
git clone http://github.com/yaoweibin/nginx_tcp_proxy_module.git
wget http://nginx.org/download/nginx-1.10.1.tar.gz
tar zxf nginx-1.10.1.tar.gz

#download openssl
wget https://www.openssl.org/source/openssl-1.0.2j.tar.gz
tar zxf openssl-1.0.2j.tar.gz

cd nginx-1.10.1
patch -p1 < ../nginx_tcp_proxy_module/tcp_1_8.patch
#enable nginx module. remove unnecessary modules to prevent installing libraries. add the openssl library otherwise this won't work
./configure \
  --add-module=../nginx_tcp_proxy_module \
  --without-http_rewrite_module \
  --without-http_gzip_module \
  --with-openssl=../openssl-1.0.2j \
  --prefix=/etc/nginx \
  --sbin-path=/usr/sbin/nginx \
  --conf-path=/etc/nginx/nginx.conf \
  --pid-path=/var/run/nginx.pid \
  --error-log-path=/var/log/nginx/error.log \
  --http-log-path=/var/log/nginx/access.log

#build. then replace the yum-installed nginx with our custom-built one
make
rm /usr/sbin/nginx
cp objs/nginx /usr/sbin/nginx

#remove tmp directory
cd ../../
rm -rf nginx-tmp
```
Chances are likely that when you run ```sudo service nginx start``` that you will encounter an error like this: ```Starting nginx: nginx: [emerg] the INET6 sockets are not supported on this platform in "[::]:80" of the "listen" directive in /etc/nginx/nginx.conf:42```. All you have to do is remove the 42nd line in nginx.conf and then try starting Nginx again. It should look like this: ```listen       [::]:80 default_server;```. 
There may also be writing errors when starting Manticore. Make sure the directory ```/etc/nginx/logs``` exists. You should get an OK after starting Nginx.

Nginx needs to be installed on the same machine and Manticore will use sudo to reload nginx. Using the sudo command shouldn't be a problem if using an Amazon EC2 instance. Also, you need a domain name that Manticore can use in order to set up custom external urls.

[[Now we are ready to start Manticore|Starting Manticore]]