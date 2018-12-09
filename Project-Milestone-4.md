# Nextcloud Deployment on Kubernetes using KubeNow and Openstack

### KubeNow Architecture (Kubernetes Cluster)
![](https://github.com/airavata-courses/airavata-nextcoud/blob/develop/Project4_Screens/KubeNow_Architecture.png)

### Nextcloud Deployment Architecture 
![](https://github.com/airavata-courses/airavata-nextcoud/blob/develop/Project4_Screens/Nextcloud%20Kubernetes.png)

### Kubernetes Dashboard 

The kubernetes dashboard is running at the following URL:
http://129.114.16.143:8001/api/v1/namespaces/kube-system/services/https:kubernetes-dashboard:/proxy/#!/role?namespace=default

### Nextcloud URL deployed in the kubernetes 

http://nextcloud.129.114.16.143.nip.io

### Steps to Deploy the Kubernetes on the KubeNow 

The following documentation provides the link to deploy the kubernetes cluster on the Openstack. The kubenow handles everything from the creation of the instance to the deployment of the cluster. It automatically links the master and the slave nodes.

https://kubenow.readthedocs.io/en/stable/getting_started/bootstrap.html#deploy-on-openstack

Hoping that the openstack command line tool is set-up the following video can be followed to deploy the same.
https://www.youtube.com/watch?v=u0GwS_QoijY


#### Kubernetes Cluster running on the TACC

![](https://github.com/airavata-courses/airavata-nextcoud/blob/develop/Project4_Screens/KubeNow.png)


### Steps to Install the Helm Chart for the nextcloud on the kubernetes Cluster

### Steps to Install and deploy the MySQL on the Kubernetes Cluster 

### References

