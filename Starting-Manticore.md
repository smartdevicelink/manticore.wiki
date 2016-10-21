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
# The port Nginx opens for web traffic. This means Manticore's webpage will be on this port
NGINX_HTTP_LISTEN=3000
# The port Nginx opens for TCP traffic
NGINX_TCP_LISTEN=3001
# Whether to turn Nginx off for local development so you can connect directly to your instance
# of core/HMI. This means you also need to directly connect to the web app. Defaults to false. 
NGINX_OFF=true
# What directory can Manticore insert Nginx conf files for the HTTP and Websocket routing
# The value shown below is the default. The directory has to be picked up by nginx so that the
# configuration files are automatically loaded. Manticore also needs write access to that directory
NGINX_MAIN_DIRECTORY=/etc/nginx/conf.d
# What directory can Manticore insert Nginx conf files for the TCP routing
# The value shown below is the default. The directory has to be picked up by nginx so that the
# configuration files are automatically loaded. Manticore also needs write access to that directory
NGINX_TCP_DIRECTORY=/etc/nginx/tcp.d
# The logging level for Manticore. Outputs logs in the root level of Manticore as manticore.log
# Not setting it defaults to printing info and error logs. Setting it to "PRODUCTION" logs only errors.
# Setting it to "DEBUG" logs debug, info, and error logs
NODE_LOGS=DEBUG
```

Note that if you change NGINX_HTTP_LISTEN and NGINX_TCP_LISTEN that you will have to modify the security group for this EC2 instance so that the ports are open to the public.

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

## Starting Manticore without Nginx

If you just want to test Manticore and don't need the routing capabilities of Nginx, or don't have a domain name to use, then you can turn Nginx off using the flag mentioned above. Note that you should not use this setup in production and the setup is really only meant for one Manticore web app on one machine.

Recall the simplified Manticore model [[here|Architecture]]. If you switch off the Nginx flag then it basically turns into this:

![Manticore No Nginx Model](https://i.imgsafe.org/40491d09c3.png)

You will use the internal urls in order to SDL connect your app and connect to the HMI.


## Starting Manticore with Nginx
You need to use a tcp directive instead of the http directive for the Nginx configuration. This means you have to go to where Nginx loads the main .conf file (usually in /etc/nginx/nginx.conf) and make a tcp directive, and inside the block you make an include to the directory located at NGINX_TCP_DIRECTORY.

Using the environment variables NGINX_TCP_DIRECTORY=/etc/nginx/tcp.d and NGINX_MAIN_DIRECTORY=/etc/nginx/conf.d edit the /etc/nginx/nginx.conf file like so:
```
# For more information on configuration, see:
#   * Official English Documentation: http://nginx.org/en/docs/
#   * Official Russian Documentation: http://nginx.org/ru/docs/

user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
pid /var/run/nginx.pid;

# Load dynamic modules. See /usr/share/nginx/README.fedora.
include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

# add the tcp directive outside the http directive and reference the directory where Manticore
# can write to for TCP proxying

tcp {
    include /etc/nginx/tcp.d/*.conf;
    access_log  /var/log/nginx/access.log;
}

http {
    # bunch of stuff here...
    # make sure there is an include pointing to NGINX_MAIN_DIRECTORY
    include /etc/nginx/conf.d/*.conf;
}
```
The app needs write permission to /etc/nginx/conf.d and /etc/nginx/tcp.d in order to write the appropriate Nginx configuration file.

Manticore is now accessible outside the internal network once it sets up the Nginx file and reloads Nginx. Your web app will be located at ```<DOMAIN_NAME>:3000```. The HTTP_PORT variable doesn't really matter, as Nginx will route the user from that external location to Manticore's port anyway.

You will use the external urls in order to SDL connect your app and connect to the HMI.
