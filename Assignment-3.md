# Dockerizing Airavata PHP Gateway

### ISSUE: https://issues.apache.org/jira/browse/AIRAVATA-2526

### PULL REQUESTS: https://github.com/apache/airavata/pull/122


The task of the Assignment was to dockerize the Airavata PGA. Currently, all the installations are through ansible scripts.

Right now, started writing the basic Dockerfile and was successful in writing the Dockerfile and building an image out of it. But configurations need to be changed to bring a working container.

**Update on Oct 2nd**

Steps to test till now

docker build -t test .

docker run --privileged -v /sys/fs/cgroup:/sys/fs/cgroup:ro -p 80:80 -d test


Container started but still unable to integrate it with rest of the services. i.e. Gateway is unable to communicate with other services. Still working on it



# Thought Process
I am in the process of writing a Dockerfile for Dockerizing Airavata PGA Gateway. My end goal is to replace the current ansible installation of Airavata PGA Gateway with a Docker Container
PR which is still developing: https://github.com/apache/airavata/pull/122
Some Considerations that I want to make:


1. Through the ansible playbook, firewalld is installed and is configured. But when the app is installed in a container, there is no need for firewalld as we can access the container only through the port exposed. The host system can be configured with firewalld which makes more sense.


2. The second thing is default configurations which need to be copied. There are many conf files and there are placeholders in those which are replaced by ansible. Whereas in Docker container creation, such configurations need to be copied without placeholders into the containers. To achieve this, my plan is to include a volume which is mounted to the container and that volume will have all the configuration files in it. The user will have the option to change configurations in those files.


Any Suggestions would be appreciated.

# Implemented Steps

From the above thought process, after having discussions, i came to a conclusion to remove firewalld from the container for various reasons and also to mount the configuration files as volumes into the container so as to get the dynamic nature of changes.


For now, having the volumes is the only suitable option.But, when there is an orhcestration layer in the picture, then the configuration management is provided by the orchestrator(Ex.docker swarm).


https://github.com/apache/airavata/pull/122


This pull request contains the files needed to be able to run the container. There are some configuration files in that pull request with default values. This can be changed and the apache server in the container can be restarted.

##  Procedure to create and start a container.

<code>
docker build -t airavata-pga-docker <path to dockerfile>
</code>

Remember that this Dockerfile looks for a file in scripts/ directory which is run.sh.

To start a docker container, there are some options to be given.


<code>
docker run  -it --net=host --name=pga_cont --privileged -v "path to--- default.conf":/etc/httpd/conf.d/default.conf:rw -v "pga_config.php.j2":/var/www/portals/gateway_id/app/config/pga_config.php:rw -v "pga-vhost.conf.j2":/etc/httpd/conf.d/pga-gateway_id.conf:rw  airavata-pga-docker

</code>



<br/><br/>
So, if there are any changes to the configuration file, they can be reflected in the container as well. PHP Configurations are automatically loaded.But apache server configurations needs a restart of apache server to reflect the configurations. 

This still needs to be fixed. But for now, docker exec can be used to restart after the configuration change.
<br/>
<code>
docker exec <container_name> apachectl -k graceful
</code>



