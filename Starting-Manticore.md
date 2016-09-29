## Set up Manticore
Manticore needs some environment variables before it can function properly. Manticore uses [dotenv](https://www.npmjs.com/package/dotenv) so all your environment variables can be stored in a .env file inside the server folder. dotenv loads those variables into the process.env object. Manticore's .gitignore will not push that file to repositories.

Here are the following env variables you need. Replace the values below with what you need
```
# IP of the local consul client agent
CONSUL_IP=127.0.0.1
# The address and route of the service which is supposed to send the connection information to the user
POST_CONNECTION_ADDR=127.0.0.1:3000/v1/address
# The name of your domain that you use to direct users to local ip addresses of cores and hmis
DOMAIN_NAME=manticore.mydomain.com
# Port of the web server
HTTP_PORT=4000
```

While in the server folder, type the following to install dependencies and start the module
```
npm install
npm start
```

Manticore is now accessible outside the internal network once it sets up the Nginx file and reloads Nginx. Your web app will be located at ```<DOMAIN_NAME>:3000```. The HTTP_PORT variable doesn't really matter, as Nginx will route the user from that external location to Manticore's port anyway.