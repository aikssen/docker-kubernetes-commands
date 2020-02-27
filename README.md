docker-machine version


## start container
docker run -p 80:80 nginx
docker run -p 3000:80 nginx     <out:in>
docker run -d --name webhost -p 80:80 nginx

## view logs
docker logs webhost


## view process
docker top webhost
docker stats webhost


## Shell
new container
docker run -it --name webhost nginx sh

existing container
docker exec -it webhost sh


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












































