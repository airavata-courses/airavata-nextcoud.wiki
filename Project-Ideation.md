# Project Proposal
Achieve pre-data staging of the files using the nextcloud file storage and explore ways to reduce the data transfer movements between the compute resources and local airavata server and eventually between the user's local desktop.

# Project Idea as User Stories

* As a user I will be able to pre-upload the file to nextcloud storage in the Storage Interface UI of the client application

* As a user I will be able to see the pre-uploaded file to the nextcloud storage in the Storage Interface UI Window of the client application

* As a user I will be able to see the option to select the pre-uploaded file during the creation of the experiment from the client application 

* As a user I will be able to select the pre-uploaded file from the storage Interface UI window during the creation of the experiment in the client application

* As a user I will be able to see the input and the output files in the Nextcloud, that are generated with the experiment completion

* As a user I will be able to see the input and output files from the Storage interface UI of the client application

* The system should reduce the redundant file transfers between the airavata file storage and the compute resources.

# Napkin Drawing
![Napkin Drawing Nextcloud-Airavata](https://github.com/airavata-courses/airavata-nextcoud/blob/master/Napkin_PreDataStage_Nextcloud.png)

# Value Proposition

* The central strength of the project lies in pre-fetching of the already uploaded file to the nextcloud. The user will be able to see the file and select the file that he has already been uploaded with the new option of the pre-upload. He would not have to re-upload the file again and would be able to select the file that has already been uploaded. 

* The advanced proposal of this project will be targeted to reduce the data movement between the compute resources and local airavata file server. This will in-turn reduce the data transfers from the compute resources and airavata server leading to improve the design of the system to make it a less error prone model with the minimal data movement 

* The future use cases be for the system will be to predict the previously uploaded file by the user during the experiment creation

# Technologies
Apache Airavata technology stack \
Nextcloud \
Keycloak \
Languages: Java and PHP 
