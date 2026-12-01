---
layout: default
title: "Docker Compose, running multiple files together"
date: 2026-11-30
---

A number of steps and commands are employed when setting up, running, updating and managing a container. What if we had to manage multiple containers? 🤔

Docker compose is a tool that allows us to carry out all these steps on multiple connected containers at a go using a single YAML file!(**docker-compose.yaml**)

It is a blueprint for a multi-container application in which the containers share a network and are managed together.
This is faster than running multiple run commands and also reduces human errors that we could make while typing out commands.

Inside the file we have;

**Service* that gives details on how we’ll build, configure and run each container of the application.

**Environmental Variables* that are external settings like passwords passed/supplied to a container at startup so that we don’t hardcode sensitive or changeable details inside the app. This secures our data and also allows for flexibility of the app to run anywhere without rewriting code.

We shall explore Docker compose in the following steps;

## Create a new workspace

A new directory for this task and an index.html file with details of our webpage.

`mkdir Day4 && cd Day4`

![workspace](newworkspace.png)

![file](index.html.png)

This index file contains the details of a simple webpage that we shall view soon. (🤓)

## Create a Compose File

A compose file has a specific standard structure that has the following sections;

**Service:* refers to the two different processes we want to manage. In this case, we have *website* and a *database*.

**Image:* specifies the image that will be used as the blueprint, for the website, `httpd:2.4` and for the database, `mysql:8.0`.
**Ports:* Maps host ports to container ports, allowing access to the website via HTTP. The database needs no published ports because it communicates internally within the Docker network.
**environment:* contains the details of the variables.
**Volumes:* defines where storage is mounted. In our case, the current host directory (`./`) is mounted inside the container.

![compose](compose.yaml.png)

## Compose Up! 😃

Our .yaml file has two services that are specified and running our command, will launch both containers concurrently. 

Since these two services communicate with each other in the application, Docker Compose automatically creates a default network that allows them to '*talk to each other*'.
Docker Compose also automatically pulls the required image which I referenced from Docker Hub registry for my usage in the build.

![compose](composeup.png)

## Webpage

I need to verify that all this has worked. (http://localhost:8080)

![web](webpage.png)

Voila, Bellissimo! 🥳

`sudo docker compose ps`

This code enables us to see the containers that are running (website and database) and the ports that are being used. Since the website container is related to port 80, it is the one that displays the webpage.
It also shows the images that are being used( these were pulled from the registry).

![composeps](composeps.png)

## Logs

Logs provide real-time records of what is going on in the application. We can either view logs for each service separately or as one list of logs for both services.

`docker compose logs`

![log](logs.png)

`docker compose logs website`

![log1](logsweb.png)

`docker compose logs database`

![log2](logdb.png)

## Hidden Network

Earlier, we establised that Docker automatically creates a network for communication between the two services. The containers can actually communicate with each other without knowing each other's addresses. Why?
Both containers have their own IP addresses, and  when the website needs to communicate with MySQL, Docker's internal DNS resolves the service name `database` to the database container's actual IP address.

This simplifies application development because Docker manages networking and service discovery for us.

## Cleanup
* `sudo docker compose stop` ; to stop both containers, which means they still exist and their details are still retained. We can restart them later if we need to. *Talk about efficiency! 🤓*

* `sudo docker compose ps -a`; to verify the successful stopping of the containers.

* `sudo docker compose down`; to completely remove the containers and the default network. This does not remove the volumes or images. This sets it apart from `docker compose stop`. 

* `ls -la`; to list and verify that both project files are still in existence.

![clean](cleanup.png)

Docker Compose is truly a lifesaver! What surprised me most was how it transforms what would otherwise be tedious into something quick and simple, with just a few commands.
