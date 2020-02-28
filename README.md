docker-machine version


## start container
```
docker run -p 80:80 nginx
docker run -p 3000:80 nginx     <out:in>
docker run -d --name webhost -p 80:80 nginx
```

## view logs
```
docker logs webhost
```

## view process
```
docker top webhost
docker stats webhost
```

## Shell
new container
```
docker run -it --name webhost nginx sh
```

existing container
```
docker exec -it webhost sh
```

## Networking
docker port webhost

use custom virtual networks for connect apps instead use the deault `bridge` network.

show networks
docker network ls

create network
docker network create my_net
docker run -d --name webhost --network my_net nginx

inspect network
docker network inspect my_net


# IMAGES
show the information of the image, ports
docker inspect nginx

docker image tag <source> <target>:<tag>


## Dockerfile
```
FROM debian:jessie
ENV VERSION 1.11
RUN apt-get install nginx
# forward response and error logs to docker collector
RUN ln -sf /dev/stdout /var/log/nginx/access.log \
    && ln -sf /dev/stderr /var/log/ngix/error.log
EXPOSE 80 443
CMD ["nginx", "-g"]
```

Build
```
docker build -t custom_nginx .
```



Example
```
FROM nginx
WORKDIR /usr/share/nginx/html
COPY index.html index.html

# from contains the CMD command
```




prune
```
docker image prune
docker system prune
docker image prune -a
docker system df   # usage space
```


## Volumes

volume created by default in the Dockerfile 
```
FROM
RUN
VOLUME /var/lib/mysq
CMD
```
This volume will be mount into the container, and it will be kep in the host.

```
docker volume ls
docker volume inspect <volume_name>
```
Name the volumes when a container is being executed. To make easy to track and delete the related volume.

## Bind mount
mount a file into a container. this file can be modified from the container.
```
docker run -d --name nginx -p 80:80 -v $(pwd):/usr/share/nginx/html nginx
```



# DOCKER-COMPOSE

```
version: "3.1"
    service: # containers, same as docker run
        servicename: # friendly name. DNS name inside the network
            image: # for build
            command: # replace the default CMD of the image
            environment: # -e of docker run
            volumes: -v o docker run
        servicename2:
    volumes: # same as docker volume create
    networks: # same as docker network create
```




# SWARM

```
docker info
docker swarm init
```

locale error:
```
sudo locale-gen "en_US.UTF-8"
```


docker service replace docker run
```
docker service --help
```

create a service
```
docker service create alpine ping 8.8.8.8
```

see service running
```
docker service ls
```

see containers
```
docker service ps vibrant_booth
docker ps -a
```


increase replicas
```
docker service update l1z2hc88qjt1 --replicas 3
```


a container can be killed and swarm will create a new one.



## 3-node swarm cluster


Create nodes, requires virtualbox
```
docker-machine create node1
docker-machine ssh node1
```

Inside a node

```
docker swarm init --advertise-addr <public ip of the node>
```

in the other nodes paste the command generated on node1
```
docker service create --replicas 3 alpine ping 8.8.8.8
docker node ps
```
the replicas will spread across the nodes


### Create a service inside the cluster
```
docker network create --driver overlay mydrupal
docker network ls
docker service create --name psql --network mydrupal -e POSTGRES_PASSWORD=pass postgres
docker service ls
docker service ps psql
docker container logs psql-xx-node-container-id
docker service create --name drupal --network mydrupal -p 80:80 drupal
# copy dns from service name > psql
```

watch how the services start...
```
watch docker service ls
```
the swarm cluster already have a load balancer to redirect trafic to the services































