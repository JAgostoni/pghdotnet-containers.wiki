# Local Environment Setup
For a simple local debugging experience, get the required local infrastructure up and running as follows.

## Get a local ActiveMQ Service Running
To communicate between micro services, this example will use Apache ActiveMQ running in a Docker container

1. Pull the image: 
`docker pull rmohr/activemq`

2. Run an instance, exposing the correct ports: 
`docker run -p 61616:61616 -p 8161:8161 rmohr/activemq`

3. Connection to the management interface to confirm: http://localhost:8161 (default login in admin/admin)