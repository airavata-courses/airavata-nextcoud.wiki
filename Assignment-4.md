# Final Report and Nextcloud Deployment on Kubernetes using KubeNow and Openstack

### System Description
This system is the integration of the nextcloud with the Apache Airavata. This is built on top of the WebDAV adapater implemented in the Airavata. 
The system integrates nextcloud and evaluates the nextcloud as the primary storage for the Apache Airavata. As the part of this course the project 1 and 2 focuses on acheieving the pre-datastaging and addition of the external drive for the nextcloud. The wiki links correponding to the project milestone 1 and 2 can be further studied for more understanding. We have worked towards nextcloud in the project 3 and 4. The project 3 and 4 focus on achieving the load balancing in nextcloud and deployment of the nextcloud using the kubernetes. 

### Final Architecture 
![](https://github.com/airavata-courses/airavata-nextcoud/blob/develop/Project4_Screens/Final_Architecture.png)

### Final Architecture Description 
The Final architecture represented shows the interaction of the nextcloud, airavata and client(user) who is creating or submitting the experiments.

The final architecture as shown represents the methodology(projects 3 and 4) that can be selected to connect with the client and the Airavata server. The methodology 1 and 2 (as in the architecture diagram) can be selected and we believe the method 2(kubernetes deployment) has more advantages in a real production environment. 

### Overall Implementation Details 
At the project 1 and 2 we tried to implement the pre-datastaging of the files at the client end with the Apache Airavata server. The option to upload a new file before the experiment creation was implemented in the project 1 and the users can upload a big file and associate it during the experiment creation time and the same file will be picked up by the airavata during the experiment creation. The addition of the external drive was also implemented in the nextcloud, this will be helpful if used in the Apache Airavata, as a jetstream instance can be used as the external storage and the further details can be found in the Project Milestone 1 and 2 wiki links.

In the project 3 and 4 we have focussed on working towards the nextcloud. As we needed to scale the nextcloud instances and distribute the load accordingly. In the project 4 we utilized the HA Proxy load balancer. The manual synchronization of the files in the nextcloud between the two instances was acheived using the LSYNC and RSYNC. The cron jobs where sceheduled to sysnchronize the database utilizing the OCC scan command of the nextcloud. 

### Testing and Deployment 
Project 1 and 2 are related to the airavata and these were implemented locally and we have uploaded the relevant videos that describe project 1 and 2. If the airavata is set-up from the nextcloud branch of the Airavata at the local fork (https://github.com/karankotz/airavata/tree/nextcloud) the changes can be successfully tested

External drive testing Wiki Link

https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Milestone-2#addition-of-the-external-drive-via-sftp-in-nextcloud

Project 3 and 4 are running on the jetstream instances and can be tested at the following links:

- Nextcloud with the HA PRoxy deployment    

https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Milestone-3#ha-proxy-load-balancer

- Nextcloud on the Kubernetes deployment 

https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#kubernetes-dashboard

https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#nextcloud-url-deployed-in-the-kubernetes

https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#steps-to-deploy-the-kubernetes-on-the-kubenow

https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#steps-to-install-the-helm-chart-for-the-nextcloud-on-the-kubernetes-cluster

https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#steps-to-install-and-deploy-the-mysql-on-the-kubernetes-cluster

### Evolution of the System throughout the Project 
- The project is a continuation to Integrate NextCloud for Apache Airavata's Data Transfer Use Cases at link https://github.com/karankotz/Apache-airavata-nextcloud-/wiki

- At the project ideation phase we focussed to derive the methodology to implement the pre-data staging of the files for the chemistry users who are running the experiments using the client applications (which utilize the apache airavata framework in the backend). The project ideation gave us an idea on how to proceed with the project accordingly. The details are at the link https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Ideation

- The methodology of the project ideation phase lead to the implementation of the pre-upload and association of the files during the experiment creation in the project milestone 1 and 2. The Seagrid-rich client of Apache was
used in order to derive the proof of concept and achieve the pre-data staging in the project milestone 1 and 2. The external drive addition was also successfully implemented in the nextcloud.
The details have been documented at the links 

    https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Milestone-1

    https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Milestone-2

- In the project milestone 3 and 4 we shifted the focus on the nextcloud and tried to evaluate the load balancing and scaling of the nextcloud instances. 

- In the project milestone 3 we introduced the HA-Proxy load balancer. We were able to acheive the load balancing using the HA-Proxy for the two of the nextcloud instances. We have used the cron jobs implementing the lsync and rsync to sync the database and files in the nextcloud backend.

   https://github.com/airavata-courses/airavata-nextcoud/wiki/Project-Milestone-3

- In the project milestone 4 we introduced the Kubernetes in our project. The kubernetes cluster was deployed in the openstack using Kubenow. A helm chart was developed for the nextcloud and the chart was used to deploy nextcloud on the kubernetes. The nextcloud url has been exposed using an ingress load balancer in the kubernetes.
The details have also been documented in this page starting at the link

   https://github.com/airavata-courses/airavata-nextcoud/wiki/Assignment-4#kubenow-architecture-kubernetes-cluster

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

Git clone the chart at the link:
https://github.com/airavata-courses/airavata-nextcoud/tree/develop/next-chart/nextchart

Go to the directory next-chart and run the following command(prior to this the Kubenow cluster is setup as the ingress controller is mapping the hostname to the domain of the kubenow cluster).
The helm package manager also needs to be installed before running this command.

`helm install --name nextchart --set domain=129.114.16.143.nip.io nextchart`

### Steps to Install and deploy the MySQL on the Kubernetes Cluster 

The MySQL can be deployed using files at the following link:
https://github.com/airavata-courses/airavata-nextcoud/tree/develop/mysql_basic

The files can be run with kubectl command 

`kubectl create -f <FileName1.yaml>` 

`kubectl create -f <FileName2.yaml>`

### Install Kubernetes cluster using kubeadm in Jetstream CentOS instance  

https://github.com/airavata-courses/airavata-nextcoud/wiki/Install-Kubernetes-cluster-using-kubeadm-in-Jetstream-CentOS-instance

`Kubernetes cluster on Centos machine, using one master node and one slave node, we can see that nextcloud, Postgres and nginx nodes are running. There are 2 nginx pods are running as the yaml descriptor file contains the replicas attribute value as 2. we can easily scale up or scale down the number of services in the cluster by modifying the value of replica:`
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/kubernetes_centos_jetstream_1.JPG)  
  
`To list the services, we will issue the following command:`  
`kubectl get svc`  
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/kubernetes_services.JPG)  

`Nginx server is exposed at 10.102.133.53 and port 80:`
`We can verify this by running a curl command: curl http://10.102.133.53:80`
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/nginx.JPG)