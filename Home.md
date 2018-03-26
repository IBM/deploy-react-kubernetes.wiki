# Short Name

Deploy a React application on Kubernetes

# Short Description

Build and deploy a React application using Docker and Kubernetes

# Offering Type

Cloud

# Introduction

Built for developers who are interested in learning how to deploy a React application on Kubernetes. This journey uses the React and Redux framework and calls the OMDb API to look up movie information based on user input. This journey can be built and run both on Docker and Kubernetes.

# Author

By Rizchel Dayao

# Code

* https://github.com/IBM/deploy-react-kubernetes/

# Demo

* http://169.47.252.45:31541/

# Video

* link to youtube video

# Overview

Do you have a front end application that contains large amounts of duplication, handles complex states, and manages large amounts of data?

React and Redux is the perfect Javascript library if your application is similar to the one described above. React provides a component based structure for everything included in an application and allows abstraction if needed to limit duplication. With Redux, it handles all of the state and can easily manage data in an application.

Once an application has been developed, it needs to be deployed for the rest of the world to see. There are many choices when looking for the right solution to manage and deploy your application. It can often be overwhelming when you're trying to pick the right solution.

If you're looking for a deployment tool that can provide automation, scalability and management of a deployed application, Kubernetes is the tool for you!

An application must be packaged into a container to deploy on Kubernetes. Docker is an open source tool that is used to package the application into a container. The container is then deployed on Kubernetes for public access. Once the application is deployed, Kubernetes handles the management, scalability and automation of the deployed application.

When the reader has completed this journey, they will understand how to:

* Containerize a React application using Docker
* Deploy and manage an application using Kubernetes

# Flow

![Flow](https://user-images.githubusercontent.com/18426780/37428522-20ad49ea-2792-11e8-8f92-5a25786e0cd3.png)

1. The user accesses the application through the web interface. The user enters a movie title into the input.  
2. The React application is rendered to the user on access.
3. The application calls the OMDb API and receives a JSON object of the response to show the user.

# Included components

* [IBM Cloud Container Service](https://console.bluemix.net/docs/containers/container_index.html): IBM Bluemix Container Service manages highly available apps inside Docker containers and Kubernetes clusters on the IBM Cloud.
* [Kubernetes Cluster](https://console.bluemix.net/docs/containers/container_index.html): Create and manage your own cloud infrastructure and use Kubernetes as your container orchestration engine.

# Featured technologies

* [Node.js](https://nodejs.org/): An open-source JavaScript run-time environment for executing server-side JavaScript code.
* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.
* [Container Orchestration](https://www.ibm.com/cloud-computing/bluemix/containers): Automating the deployment, scaling and management of containerized applications.

# Blog

* https://developer.ibm.com/code/2018/02/09/deploy-app-kubernetes/

# Links

* **Container Orchestration Code Patterns**: Enjoyed this Code Pattern? Check out our other [Container Orchestration Code Patterns](https://developer.ibm.com/code/technologies/container-orchestration/).
* **Kubernetes on IBM Cloud**: Deliver your apps with the combined the power of [Kubernetes and Docker on IBM Cloud](https://www.ibm.com/cloud-computing/bluemix/containers)
* [React](https://reactjs.org/)
* [Redux](https://redux.js.org/basics/usage-with-react)
* [Docker](https://www.docker.com/)
* [Kubernetes](https://kubernetes.io/)
