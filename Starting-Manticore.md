## Set up Manticore
Manticore needs some environment variables before it can function properly. Manticore uses [dotenv](https://www.npmjs.com/package/dotenv) so all your environment variables can be stored in a .env file inside the server folder. dotenv loads those variables into the process.env object. Manticore's .gitignore will not push that file to repositories.

Here are the following env variables you need. Replace the values below with what you need
```
# IP of the local consul and nomad client agent
CLIENT_AGENT_IP=127.0.0.1
# The address and route of the service which is supposed to send the connection information to the user
POST_CONNECTION_ADDR=127.0.0.1:3000/v1/address
# The name of your domain that you use to direct users to local ip addresses of cores and hmis
DOMAIN_NAME=manticore.mydomain.com
# Port of the web server. Doesn't matter what it is, really
HTTP_PORT=4000
# The port HAProxy opens for web traffic. This means Manticore's webpage will be on this port
HAPROXY_HTTP_LISTEN=3000
# Whether to turn HAProxy off for local development so you can connect directly to your instance
# of core/HMI. This means you also need to directly connect to the web app. Defaults to false. 
HAPROXY_OFF=true
# The lowest port and highest number that HAProxy can open ports on for TCP connections. Make sure your security groups are configured so that these ports can be accessed from anywhere and that there are no other programs on your OS that are currently using these ports. You do not need to include these if HAPROXY_OFF=true
TCP_PORT_RANGE_START=5100
TCP_PORT_RANGE_END=5900
# The logging level for Manticore. Outputs logs in the root level of Manticore as manticore.log
# Not setting it defaults to printing info and error logs. Setting it to "PRODUCTION" logs only errors.
# Setting it to "DEBUG" logs debug, info, and error logs
NODE_LOGS=DEBUG
```

## Installing Nodejs and NPM
You need Nodejs and NPM in order to install Nodejs packages and start Manticore. Here are the instructions for installing NVM, which can easily install different version of Nodejs for you.

```
# See https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-a-centos-7-server
curl https://raw.githubusercontent.com/creationix/nvm/v0.13.1/install.sh | bash
source ~/.bash_profile
```
Now do ```nvm ls-remote``` to see available versions and run 

```
nvm install <version string>
nvm use <version string>
nvm alias default <version string>
```


## Start Manticore

While in the server folder, type the following to install dependencies and start the module.
```
npm install
npm start
```

## Starting Manticore without HAProxy

If you just want to test Manticore and don't need the routing capabilities of HAProxy, or don't have a domain name to use, then you can turn HAProxy off using the flag mentioned above. Note that you should not use this setup in production and the setup is really only meant for one Manticore web app on one machine.

Recall the simplified Manticore model [[here|Architecture]]. If you switch off the HAProxy flag then it basically turns into this:

![Manticore No HAProxy Model](https://i.imgsafe.org/b84e9da997.png)

You will use the internal urls in order to SDL connect your app and connect to the HMI.

## Starting Manticore with HAProxy

Manticore will be accessible outside the internal network once it sets up the HAProxy file and reloads HAProxy. Your web app will be located at ```<DOMAIN_NAME>:3000```. The HTTP_PORT variable doesn't really matter, as HAProxy will route the user from that external location to Manticore's port anyway.

You will use the external urls in order to SDL connect your app and connect to the HMI.
