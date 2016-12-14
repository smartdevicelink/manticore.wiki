## Set up Manticore
Manticore runs in a Docker container and is provisioned by Nomad, just like with sdl_core and an HMI. However, Manticore needs some environment variables before it can function properly. Everything you need to generate and submit the Manticore job file is created for you under the build/ folder. All you need to do is pass in the appropriate environment variables. Manticore uses [dotenv](https://www.npmjs.com/package/dotenv) so all your environment variables can be stored in a .env file inside the build/ folder. Manticore's .gitignore will not push that file to repositories.

## Environment variables

Here are the following variables you need. Replace the values below with what you need

### For any development
```
# IP of the local consul and nomad client agent
CLIENT_AGENT_IP=127.0.0.1
# The address and route of the service which is supposed to send the connection information to the user
POST_CONNECTION_ADDR=127.0.0.1:3000/v1/address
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

## Starting Manticore without HAProxy

If you just want to test Manticore and don't need the routing capabilities of HAProxy, or don't have a domain name to use, then you can turn HAProxy off using the flag mentioned above. Note that you should not use this setup in production and the setup is really only meant for one Manticore web app on one machine.

Recall the simplified Manticore model [[here|Architecture]]. If you switch off the HAProxy flag then it basically turns into this:

![Manticore No HAProxy Model](https://i.imgsafe.org/b84e9da997.png)

You will use the internal urls in order to SDL connect your app and connect to the HMI.

## Starting Manticore with HAProxy

Manticore will be accessible outside the internal network once it sets up the HAProxy file and reloads HAProxy. Your web app will be located at ```<DOMAIN_NAME>:3000```. The HTTP_PORT variable doesn't really matter, as HAProxy will route the user from that external location to Manticore's port anyway.

You will use the external urls in order to SDL connect your app and connect to the HMI.

## Increasing the speed of running Docker containers

When Manticore receives a request to create a new core or HMI, it will pull the appropriate images down from docker hub every time because it removes the images when they're done being used. If you want to make the creation of these containers super fast, add the following option for your Nomad client agent running core and hmi in your hcl file:
```
client {
  options {
    "docker.cleanup.image" = "false"
  }
}

```

[[The next article has some stats about the resources consumed|Resource Consumption Data]]