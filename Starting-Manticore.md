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
# Port of the web server
HTTP_PORT=4000
# Whether to turn Nginx off for local development so you can connect directly to your instance
# of core/HMI. This means you also need to directly connect to the web app. Defaults to false. 
NGINX_OFF=true
# The logging level for Manticore. Outputs logs in the root level of Manticore as manticore.log
# Not setting it defaults to printing info and error logs. Setting it to "PRODUCTION" logs only errors.
# Setting it to "DEBUG" logs debug, info, and error logs
NODE_LOGS=DEBUG
```

While in the server folder, type the following to install dependencies and start the module
```
npm install
npm start
```

## Starting Manticore with Nginx

Manticore is now accessible outside the internal network once it sets up the Nginx file and reloads Nginx. Your web app will be located at ```<DOMAIN_NAME>:3000```. The HTTP_PORT variable doesn't really matter, as Nginx will route the user from that external location to Manticore's port anyway.

The app needs write permission to /etc/nginx/conf.d in order to write the appropriate Nginx configuration file. Furthermore, nginx needs to be installed on the same machine and Manticore will use sudo to reload nginx. Using the sudo command shouldn't be a problem if using an Amazon EC2 instance. Finally, you need a domain name that Manticore can use in order to set up custom external urls.
You will use the external urls in order to SDL connect your app and connect to the HMI.

## Starting Manticore without Nginx

If you just want to test Manticore and don't need the routing capabilities of Nginx, or don't have a domain name to use, then you can turn Nginx off using the flag mentioned above. Note that you should not use this setup in production and the setup is really only meant for one Manticore web app on one machine.

Recall the simplified Manticore model [[here|Architecture]]. If you switch off the Nginx flag then it basically turns into this:

![Manticore No Nginx Model](https://i.imgsafe.org/40491d09c3.png)

You will use the internal urls in order to SDL connect your app and connect to the HMI.
