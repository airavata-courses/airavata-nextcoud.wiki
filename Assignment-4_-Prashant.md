# Final Report and Nextcloud Deployment on Kubernetes on JetStream CentOS Instance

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