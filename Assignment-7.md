# Airavata-PGA on Kubernetes

First thing is to setup a cluster to deploy Kubernetes. Cluster, in this case, is nothing but two instances which fall on the same Subnet.

There are many ways in which Kubernetes can be set up.But I tried setting up it in terms of a private cluster starting from scratch and given a bare metal instance what are the different installations that are required to setup a cluster to run Kubernetes with Airavata Components.

## Using Baremetal Cluster

* Initially launch two Jetstream instances in a private network
* Create a subnet that can be used by the services to allocate themselves an IP Address. Kubernetes allocates an IP address from the subnet lease that was provided to it

