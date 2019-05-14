In this wiki I'm gonna write things that I did in order to deploy Kutt in production. Of course I can't cover everything, you can always do your extra actions to make the app even faster, secure and more stable.

# Sections
* [Server](#neo4j)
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
Now we need a way to run some CYPHER queries. You can run command in CLI but I like to run queries in the desktop app's browser. For some of these queries you might need to create some links and visit them to create records in the database.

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
Now copy both `config.example.js` files to `config.js` in their folders respectively and fill  them based on the comments inside them.

#### 🚀 Run
```
pm2 start ecosystem.config.js
```
Now the app is all up and running!

## NGINX
## SSL