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