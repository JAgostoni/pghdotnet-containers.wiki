# Local Environment Setup
For a simple local debugging experience, get the required local infrastructure up and running as follows.

## Create a Docker network for this sample
Since the services will need to reach each other with Docker, we'll put them in the same network:

`docker create network netug`

Note the --network parameters used in the below commands.

## Get a local ActiveMQ service running
To communicate between micro services, this example will use Apache ActiveMQ running in a Docker container

1. Pull the image: 
`docker pull rmohr/activemq`

2. Run an instance, exposing the correct ports: 
`docker run -d -p 61616:61616 -p 8161:8161 --name netug-activemq --network netug rmohr/activemq`

3. Connection to the management interface to confirm: http://localhost:8161 (default login in admin/admin)

## Get a local Redis cache service running
To store cached "products" for fast retrieval we'll need a Redis cache service up-and-running.
1. Pull the image: 
`docker pull redis`

2. Run an instance, exposing the correct ports: 
`docker run -d -p 6379:6379 --name netug-redis --network netug redis`
3. Open the redis-cli to confirm everything is working:
`docker exec -it netug-redis redis-cli`