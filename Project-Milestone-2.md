# Tasks Achieved for the project Milestone 2

### Pre-data Staging
The pre-data staging has been achieved using the nextcloud from the client end. The approach followed was to pick up the file from the nextcloud list of the files from the UI and  register the remote path instead of the local path in the seagrid-rich client using the nextcloud APIs that were developed for this client.

The WebDAV adapter handles the flow of the output files from the backend in Airavata.

#### Flow Diagram 
![Data Flow Diagram](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/dataflowdigram.png)

We will try to focus on improvising this and follow another approach that will let the airavata know beforehand if the file is pre-staged. The idea has been devised and communicated to the Airavata Dev List.

### Addition of the external drive via SFTP in nextcloud

The external drive has been added in nextcloud and the users can upload the files to the external drive, we have used the jetstream instance as the external drive.

Flow Diagram:
![](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/Nextcloud%20File%20Storage.png)

This can be tested at the following link.

http://149.165.156.34/ (Please ping me if you need the credentials to test)

“ExperimentFiles” folder points to the external drive storage
![External Drive ](https://github.com/airavata-courses/airavata-nextcoud/blob/karan_develop/nextcloudexternaldrive.png)

### Ui for the client end to pre-stage and pre-upload the input files.

### The option for the users to upload a set of the zip files in the bulk and unarchive the files has been provided in the seagrid-rich client.

### Evaluation of the Docker build for the Airavata and set-up of Airavata in the centOS image in jetstream in progress.

To test the client it needs the running airavata server, and we are in the process of setting up the airavata in the jetstream instance of the centOS.

In the mean-while, please follow the following video that represents the changes using the client side changes.

https://drive.google.com/file/d/1evaVBl83yCOV9j6oNI_e3Qa5PW8DYffv/view?usp=sharing


