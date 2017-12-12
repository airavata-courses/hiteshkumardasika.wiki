# FINAL REPORT - SCIENTIFIC GATEWAY ARCHITECTURES

## Assignment 4

Containerizing Airavata PGA Components [Airavata PGA](https://github.com/airavata-courses/hiteshkumardasika/wiki/Assignment-3)

Next Assignments are all related to Orchestrating Airavata Components using Kubernetes.


## MAIN FOCUS - PROBLEM STATEMENT
Bringing in Micro Service Architecture into the Airavata Framework. First thing is to containerize Airavata components.Then, Orchestration of Airavata Components with the help of Kubernetes on Private Cloud([JetStream](https://jetstream-cloud.org/)). This requires the following to be done
* Containerization of Airavata Components. Focus was more on containerizing Airavata -PGA ([Assignment -3](https://github.com/airavata-courses/hiteshkumardasika/wiki/Assignment-3))

* Understanding Kubernetes Orchestration Engine and how well it fits with the Airavata Architecture.

* Orchestrate all the existing Components of Airavata

## Why Kubernetes? --  Solution Method

Kubernetes orchestration engine has become pretty popular for container orchestration environments. Its competitor is Apache Mesos and DCOS in the opensource world. DCOS gives a complete flexibility in managing clusters as the Operating system is built for that and Mesos performs more than Orchestration. But, Kubernetes is solely intended for orchestration and on top of it, other layers of a(any) framework can be used as per the requirement. The aim here is to test out Kubernetes as solely an Orchestration Engine for Airavata, unlike Mesos-DCOS.

## Kubernetes on Airavata

First thing is to setup a cluster to deploy Kubernetes. Cluster, in this case, is nothing but two instances which fall on the same Subnet.

There are many ways in which Kubernetes can be set up.But I tried setting up it in terms of a private cluster starting from scratch and given a bare metal instance what are the different installations that are required to setup a cluster to run Kubernetes with Airavata Components.

### Using Baremetal Cluster

* Initially launch two Jetstream instances on a private network
* Create a subnet that can be used by the services to allocate themselves an IP Address. Kubernetes allocates an IP address from the subnet lease that was provided to it
* There are some installations that need to be made in each instance. This task can be automated.But, for now they are manual steps.

### Installations on each instance

As all of them are CENTOS based instances, we can create a repo in all of those instances and yum install through that repo and also other installations can be done easily

`vim /etc/yum.repos.d/virt7-docker-common-release.repo`

`[virt7-docker-common-release]
name=virt7-docker-common-release
baseurl=http://cbs.centos.org/repos/virt7-docker-common-release/x86_64/os/
gpgcheck=0`

Next, run the following command on each of the instances to be launched

`yum -y install --enablerepo=virt7-docker-common-release kubernetes etcd flannel`

As you can clearly observe, these are steps which can be automated through ansible scripts. Hence they shouldn't be a hindrance to the use.

### Kubernetes Configuration files

After successful Kubernetes installation, there will be a config file in 
`/etc/kubernetes/config` which needs to be changed which indicate the master node's ip adress etc..File comments can tell the details of each line in the file.


### ETCD Configuration on Master

ETCD is a key-value pair storage service for the complete cluster. It stores the details of the Cluster allocated subnet and the ip addresses that are allocated to the subnet. To add the subnet that is leased, execute the following command on master

`etcdctl mkdir /kube-centos/network`

`etcdctl mk /kube-centos/network/config "{ \"Network\": \"<subnet-address>\", \"SubnetLen\": 24, \"Backend\": { \"Type\": \"vxlan\" } }"`

### Kubelet Configurations on the Master

kubelet is the binary which does the kubernetes work. Hence on each instance, the kubelet can be configured as per the needs. Only main config that needs to be changed would be to include the host IP address if you donot want the hostname of the instance to be used.


### Configuring flanneld

Flanneld is a service which controls the subnet. When a new instance is added, flanneld allocates an Ip from the subnet that is reserved. It refers to etcd to get the allocated subnet and leases out an IP address from it.

Now, configuration file of flanneld contains a line which tells the flanneld service to look for etcd subnet details. 

`FLANNEL_ETCD_PREFIX="/kube-centos/network"`

Enter the prefix that was created above in etcd case.



Kubernetes cluster is ready to be used.


### [Example Configuration in this Commit](https://github.com/apache/airavata/pull/138/commits/ef34e6cabd2af77b039cd020b3434890d5dea56a#diff-f68c4b36953242e20ad5d0188b28a577)

### Docker Private Registry Setup

To facilitate the image storage, I have tried using a private registry instead of using the Public Docker registry as my aim was to create a complete private cluster.

Docker registry is just a docker container that can be used to pull and push images to or from it. It requires a password authentication to log into it. Hence first step is to setup a htpasswd file. Follow these steps..

`mkdir /opt/registry/auth`

Next step, start the docker registry container

`docker run --entrypoint htpasswd registry:2 -Bbn admin <insert-password> >> /opt/registry/auth/htpasswd`

Next step is to configure SSL Certificates for the registry. Certificates can be stored in 

'mkdir /opt/registry/cert && cd /opt/registry/cert'

'cat my-cert.crt DigiCertCA.crt > registry-cert.crt'

Create a directory to store the image data

`mkdir /opt/registry/data`

Next use the docker-compose yaml to start the registry


### Starting all the Components

To start deployments of each service, proceed to each directory and run the following command

`kubectl create -f <####-deploy.yaml>`

![Example ](https://github.com/hiteshkumardasika/airavata/blob/ef34e6cabd2af77b039cd020b3434890d5dea56a/dev-tools/kubernetes/example_1.png)

Every directory has this file to start the deployment of the Services.


Next step is to make the services out of deployments

`kubectl create -f <###-service>.yaml`



This should setup airavata full application


## Conclusion

Kubernetes is a reliable orchestration Engine that can be used to orchestrate components of Airavata. Kubernetes takes care of launching service components as per the resource usage and it is also fault tolerant.  


## BOOK-KEEPING 

[JIRA FOR ASSIGNMENT 3](https://issues.apache.org/jira/browse/AIRAVATA-2526)

[JIRA For Later Assignments](https://issues.apache.org/jira/browse/AIRAVATA-2556)

[DEV LIST DISCUSSION](http://mail-archives.apache.org/mod_mbox/airavata-dev/201709.mbox/browser)

[PULL REQUEST](https://github.com/apache/airavata/pull/138)




















