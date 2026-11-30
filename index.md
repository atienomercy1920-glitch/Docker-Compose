---
layout: default
title: "Docker Compose, running multiple files together"
date: 2026-11-30
---

A number of steps and commands are employed when setting up, running, updating and managing a container. What if we had to manage multiple containers? 🤔
Docker compose is a tool that allows us to carry out all these steps on multiple connected containers at a go using a single file!(**docker-compose.yaml**)
It is a blueprint for a multi-container application in which the containers share a network and are managed together.
This is faster than running multiple run commands and also reduces human errors that we could make while typing out commands.
Inside the file we have;
**Service* that gives details on how we’ll build, configure and run each container of the application.
**Environmental Variables* that are external settings like passwords passed/supplied to a container at startup so that we don’t hardcode sensitive or changeable details inside the app. This secures our data and also allows for flexibility of the app to run anywhere without rewriting code.

We shall explore Docker compose in the follwoing steps;

## Create a new workspace

A new directory for this task and an index.html file with details of our webpage.