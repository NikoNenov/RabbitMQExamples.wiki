## Install **Docker Desktop**

Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/)

<img src="https://user-images.githubusercontent.com/58419445/160407284-f2c0832e-21c1-4d04-95a9-383487bb884f.jpg" width="450">

## Pull RabbitMQ
Copy and paste this command into your terminal and then come back to Docker Desktop.
```bash 
docker pull rabbitmq:3.9-management
```
or 
```bash 
docker pull rabbitmq:3.8-management
```
<img src="https://user-images.githubusercontent.com/58419445/160411680-742d8060-f91e-4f15-a9d9-bcaa22b1fcea.jpg" width="450">

## Run RabbitMQ
Start a RabbitMQ container using the following command.
```bash 
docker run --rm -it -p 15672:15672 -p 5672:5672 rabbitmq:3.9-management
```
or 
```bash 
docker run --rm -it -p 15672:15672 -p 5672:5672 rabbitmq:3.9-management
```
In the command above, the port **5672** is used for the RabbitMQ **client** connections, and the port **15672** is for the RabbitMQ management **website**. 






