## Load Balanced Architecture of Nextcloud Instances 
![Architecture](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/Nextcloud%20Load%20Balancing%20.png)

## Technologies and Tools Used:

### HA Proxy Load Balancer:

We have achieved the load balancing of the nextcloud application servers using the HA Proxy. HA Proxy load balancer is configured in the instance 129.114.104.251. The steps to configure the HA proxy has been mentioned in the wiki :  
https://github.com/airavata-courses/airavata-nextcoud/wiki/Load-Balancing-through-HAProxy

The statistics of the two load balanced Nextcloud instances  can be viewed at the url: \
http://129.114.104.251:9000/haproxy_stats

The outer url has been exposed at the link: \
http://129.114.104.251:8080


### HA Proxy Statastics when the two instances are up:
![](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/InstancesUp.png)

### HA Proxy Statastics when one of the instance is down:
![](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/OneInstanceDown.png)

## File Server Synchronization 
Since the file servers will be stateful and the files which are updated need to synchronized to the other instance of the nextcloud. The synchronized files also need to be updated in the database of the nextcloud. In order to achieve the file synchronization we have used the lsync daemon that will keep the two of the remote files in the sync.
The configuration files can be found at the following link: \
https://github.com/airavata-courses/airavata-nextcoud/tree/karan_develop/Lsyncd%20Configuration%20Files

## Database Server Synchronization
The Mysql databases are in sync using the cronjob. The cronjob utilizes the OCC:Scan command of nextcloud, and enables the synchronization of the databases from the backend.

## Authentication 
The authentication between the servers is in sync using the app built for the nextcloud at the following link:
https://github.com/karankotz/airavata-nextcloud-app

**Automated the deployment of nextcloud instances:**  

https://github.com/airavata-courses/airavata-nextcoud/wiki/Automation-of-deployment-of-nextcloud-server