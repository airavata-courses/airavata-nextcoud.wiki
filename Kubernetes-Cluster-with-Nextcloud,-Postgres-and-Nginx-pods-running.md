### Running the Kubernetes cluster with one master and one worker pod

`Kubernetes cluster on Centos machine, using one master node and one slave node, we can see that nextcloud, Postgres and nginx nodes are running. There are 2 nginx pods are running as the yaml descriptor file contains the replicas attribute value as 2. we can easily scale up or scale down the number of services in the cluster by modifying the value of replica:`
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/kubernetes_centos_jetstream_1.JPG)  
  
`To list the services, we will issue the following command:`  
`kubectl get svc`  
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/kubernetes_services.JPG)  

`Nginx server is exposed at 10.102.133.53 and port 80:`
`We can verify this by running a curl command: curl http://10.102.133.53:80`
![](https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/nginx.JPG)