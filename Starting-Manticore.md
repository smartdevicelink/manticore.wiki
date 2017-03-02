# Needs updating...

## Set up Manticore
Manticore runs in a Docker container and is provisioned by Nomad, just like with sdl_core and an HMI. However, Manticore needs some environment variables before it can function properly. Everything you need to generate and submit the Manticore job file is created for you under the build/ folder. All you need to do is pass in the appropriate environment variables. Manticore uses [dotenv](https://www.npmjs.com/package/dotenv) so all your environment variables can be stored in a .env file inside the build/ folder. Manticore's .gitignore will not push that file to repositories.

## Environment variables

Here are the following variables you need. Replace the values below with what you need

### For any development
```
# IP of the local consul and nomad client agent
CLIENT_AGENT_IP=127.0.0.1
# Port of the web server. Doesn't matter what it is, really
HTTP_PORT=4000
# The logging level for Manticore. Outputs logs in the root level of Manticore as manticore.log
# Not setting it defaults to printing info and error logs. Setting it to "PRODUCTION" logs only errors.
# Setting it to "DEBUG" logs debug, info, and error logs
NODE_LOGS=DEBUG
```

### For development in Amazon
```
# You do not need to include any of these if you set HAPROXY_OFF=true
# The name of your domain that you use to direct users to local ip addresses of cores and hmis
DOMAIN_NAME=manticore.mydomain.com
# The port HAProxy opens for web traffic. This means Manticore's webpage will be on this port
HAPROXY_HTTP_LISTEN=3000
# The lowest port and highest number that HAProxy can open ports on for TCP connections. 
# Make sure your security groups are configured so that these ports can be accessed from anywhere 
# and that there are no other programs on your OS that are currently using these ports.
TCP_PORT_RANGE_START=5100
TCP_PORT_RANGE_END=5900
```

### For local development
```
# Whether to turn HAProxy off for local development so you can connect directly to your instance
# of core/HMI. This means you also need to directly connect to the web app. Defaults to false. 
HAPROXY_OFF=true
```

## Start Manticore

While in the build folder (NOT THE SERVER FOLDER), type the following to install dependencies and start the job submission process
```
npm install
npm start
```

You can check your status of jobs running the following:
```
# For all jobs
nomad status -address=http://<IP of this machine>:4646 
# For specifically Manticore
nomad status -address=http://<IP of this machine>:4646 manticore
```

[[Here's what you have to do if you want HTTPS and SSL through the ELB|Setting up the ELB]]