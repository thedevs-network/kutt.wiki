In this wiki I'm gonna write things that I did in order to deploy Kutt in production. Of course I can't cover everything, you can always do your extra actions to make the app even faster, secure and more stable.

# Sections
* [Server](#server)
* [Neo4j](#neo4j)
* [Redis](#redis)
* [Kutt](#kutt)
* [NGINX (reverse proxy)](#nginx)
* [SSL](#ssl)

## Server
Kutt is running in two different VPS instances. Both of them are running in Debian. One of them is for hosting Neo4j database, which I started with 1 core CPU and 2GB of RAM, but since the app has got huge I upgraded it and it now has 2 CPU cores and 6GB of RAM. The other one is for Kutt app itself, with 1 CPU core and 1GB of RAM.

## Neo4j
I basically just followed [Neo4j's official documentation](https://neo4j.com/docs/operations-manual/current/installation/linux/debian/) on how to install it on Debian. Important things is to make sure you have Java 8 installed on your machine and if you have multiple versions of Java installed, then read [their docs](https://neo4j.com/docs/operations-manual/current/installation/linux/debian/#multiple-java-versions) on how to deal with it. This is the steps I went through:

#### Install Java 8
```
sudo apt-get update
sudo apt-get install default-jre
```

#### Add the repository
```
wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -
echo 'deb https://debian.neo4j.org/repo stable/' | sudo tee -a /etc/apt/sources.list.d/neo4j.list
sudo apt-get update
```

#### Install Neo4j
```
sudo apt-get install neo4j=1:3.5.5
```

#### Set password for database
You can change the password using the desktop app too.
```
neo4j-admin set-initial-password YOUR_PASSWORD_HERE
```

#### Config Neo4j
The path for config file in Debian is `/etc/neo4j/neo4j.conf`. Find the path of config file for your machine [in their docs](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/).

You can find the full reference for the config file in [Configuration settings](https://neo4j.com/docs/operations-manual/current/reference/configuration-settings/). The only thing I'd usually change is to allow the database to be available remotely:
```
# Bolt connector
dbms.connector.bolt.enabled=true
dbms.connector.bolt.tls_level=OPTIONAL
dbms.connector.bolt.listen_address=0.0.0.0:7687
```
I have also updated the settings for the amount of RAM that Neo4j needs to take. You probably don't need to change this since Neo4j will calculate it based on available resources.
```
dbms.memory.heap.initial_size=1024m
dbms.memory.heap.max_size=1024m
```
#### Start
Start the database:
```
sudo service neo4j start
```
#### Assing indexes and constraints
Now we need a way to run some CYPHER queries. You can run commands in CLI by using [cypher-shell](https://neo4j.com/docs/operations-manual/current/tools/cypher-shell/) but I like to run queries on the desktop app's browser. For some of these queries you might need to create some links and visit them to create records in the database.

First gonna add index to link nodes, it reduce the time that it takes to get links:
```
CREATE INDEX ON :URL(id)
```
Then let's add some constraints, to make sure we don't get duplicated views in our database:
```
CREATE CONSTRAINT ON (d:DATE) ASSERT d.date IS UNIQUE
CREATE CONSTRAINT ON (o:OS) ASSERT o.os IS UNIQUE
CREATE CONSTRAINT ON (r:REFERRER) ASSERT r.referrer IS UNIQUE
CREATE CONSTRAINT ON (c:COUNTRY) ASSERT c.country IS UNIQUE
CREATE CONSTRAINT ON (b:BROWSER) ASSERT b.browser IS UNIQUE
```

## Redis
Redis is optional, if you don't want to use Redis as a cache layer you can skip it and set REDIS_DISABLED to true in the server config file.

Install Redis in Debian using the following command:
```
sudo apt-get install redis-server
```
And then run it:
```
sudo systemctl enable redis-server.service
```
## Kutt
#### Node.js
Kutt is a Node.js app, so first we need to [install Node.js](https://nodejs.org/en/download/package-manager/):
```
curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
sudo apt-get install -y nodejs
```
#### PM2
Then let's install [PM2](https://www.npmjs.com/package/pm2), it's a process manager that's gonna help us keep our app alive even if any errors happen:
```
sudo npm install pm2 -g
```
Create a file named `ecosystem.config.js` in the app's root folder with the following content:
```javascript
module.exports = {
  apps: [
    {
      name: 'Kutt',
      script: 'server/server.js',
      env: {
        NODE_ENV: 'production',
      },
    },
  ],
};
```
#### Config
Pull the code from the repository. Now copy both `config.example.js` files to `config.js` in their folders respectively and fill  them based on the comments inside them. Install dependencies and build the app by running the next commands while you're in the root folder:
```
npm install
npm run build
```

#### 🚀 Run
```
pm2 start ecosystem.config.js
```
Now the app is all up and running!

## NGINX
This is my NGINX config, note that this relies on the Let's Encrypts cert files, see the next section on how to add Let's Encrypt. Note than you need the change the domain name and the port to match your website.
```nginx
proxy_cache_path /home/pouria/.nginxcache levels=1:2 keys_zone=my_cache:10m max_size=10g 
                 inactive=60m use_temp_path=off;

# Advanced config for NGINX
	server_tokens off;
	add_header X-XSS-Protection "1; mode=block";
	add_header X-Content-Type-Options nosniff;

# Redirect all HTTP traffic to HTTPS
server {
	if ($host = kutt.it) {
			return 301 https://$host$request_uri;
	} # managed by Certbot

	listen 80;
	server_name www.kutt.it kutt.it;
	return 301 https://$host$request_uri;
}

# SSL configuration
server {
	listen 443 ssl default deferred;
	server_name www.kutt.it kutt.it;
	ssl_certificate /etc/letsencrypt/live/kutt.it/fullchain.pem; # managed by Certbot
	ssl_certificate_key /etc/letsencrypt/live/kutt.it/privkey.pem; # managed by Certbot
  
	# Improve HTTPS performance with session resumption
	ssl_session_cache shared:SSL:10m;
	ssl_session_timeout 5m;

	# Enable server-side protection against BEAST attacks
	ssl_prefer_server_ciphers on;
	ssl_ciphers ECDH+AESGCM:ECDH+AES256:ECDH+AES128:DH+3DES:!ADH:!AECDH:!MD5;
  		
	# Disable SSLv3
	ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

	# Enable HSTS (https://developer.mozilla.org/en-US/docs/Security/HTTP_Strict_Transport_Security)
	add_header Strict-Transport-Security "max-age=63072000; includeSubdomains";  

	# Enable OCSP stapling (http://blog.mozilla.org/security/2013/07/29/ocsp-stapling-in-firefox)
	ssl_stapling on;
	ssl_stapling_verify on;
	ssl_trusted_certificate /etc/letsencrypt/live/kutt.it/fullchain.pem;
	resolver 8.8.8.8 8.8.4.4 valid=300s;
	resolver_timeout 5s;
	proxy_set_header  X-Real-IP  $remote_addr;
	proxy_set_header Upgrade $http_upgrade;
	proxy_set_header Connection 'upgrade';
	proxy_set_header Host $host;
	proxy_cache_bypass $http_upgrade;

	location / {
		proxy_cache my_cache;
		proxy_cache_revalidate on;
		proxy_cache_min_uses 3;
		proxy_cache_background_update on;
		proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
		proxy_cache_lock on;
		proxy_pass http://localhost:8888;
		proxy_http_version 1.1;
	}

	location /api/url/sharex {
		proxy_pass        http://localhost:8888/api/url/submit;
		proxy_redirect    off;
		proxy_set_header  Upgrade $http_upgrade;
		proxy_set_header  Connection "upgrade";
		proxy_set_header  Host $host;
		proxy_set_header  X-Real-IP $remote_addr;
		proxy_set_header  X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header  X-Forwarded-Proto $scheme;
		proxy_set_header Content-Type application/json;
		proxy_set_body $http_target;
	}
}
```
## SSL
As seen above, I used Let's Encrypt to bring HTTPS and SSL to Kutt. Please read [their documentation](https://certbot.eff.org/lets-encrypt/debianjessie-nginx) if you want to use Let's Encrypt. I also use [Cloudflare](https://www.cloudflare.com/) on top of that to make the app safer.