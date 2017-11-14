### Progress on November 13

Till now, it was all about exploring, understanding, containerizing and orchestrating all the components of airavata. As I am trying to bring up the PGA component of Airavata, there were some problems that I faced.

The first problem is that the pga Dockerfile has a CMD option which will be run everytime the container is started. It technically runs apache server in the foreground thereby the process doesnt end.  But this is not working with Kubernetes (Still didn't figure it out).

Next, setting up a private docker registry so that the images can be pulled by different pods. This is essential because for a pod to start, the docker image needs to be present in each and every node. If not the image should be at a central place like docker registry.

Docker registry has been setup and trying to bring up all the services in different pods. Each pod will have its own IP Address and hence the communication happens.