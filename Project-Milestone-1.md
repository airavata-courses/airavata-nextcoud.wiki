## Step - 1 Implementation Diagram

![](https://github.com/airavata-courses/airavata-nextcoud/blob/projectMilestone1/Step%201%20Implementation%20Diagram.png)

* The first step in the project was to provide the option for the users to upload the files to the nextcloud outside the experiment creation window.
* This option will enable the users  to pre-stage the input experiment files to the Nextcloud.
* The following pull requests achieve the step 1 in the client code of the project

  1> UI for prestage upload in seagrid-rich-client \
     https://github.com/airavata-courses/airavata-nextcoud/pull/10 

  2> Backend changes for Pre-FileUpload option \
     https://github.com/airavata-courses/airavata-nextcoud/pull/12 


## Nextcloud 
* The nextcloud has been deployed and running at the following instance 
  http://149.165.156.34/index.php/login
  Please create the account at the link https://dev.seagrid.org/create to get access to the nextcloud.

## Jenkins 
* The jenkins has been integrated with the master and development branch of this project and \
  is running at the instance http://149.165.157.194:8081 (Please email if you need the credentials at karankotz@gmail.com / prashantmodak@gmail.com / prkumoda@iu.edu)

![](https://github.com/airavata-courses/airavata-nextcoud/blob/projectMilestone1/screenshots/Jenkins_Test_Develop_Branch.PNG)

## Demo
The build steps for the client code are as follows:
In order to test the code, the Apache Airavata need to locally set-up and installed.
Since there are some complicated tasks to test this we have added the demo at the following link:

https://drive.google.com/file/d/1-2qMk18Mj2OmGJ2ShuI7hDBEEmkD1sFf/view?usp=sharing

# Generate the application
	1. Build the latest copy of the master branch of Apache Airavata
	2. Go to jamberoo-libs directory and execute mvn_install_libs.sh
	3. Execute `mvn -P update-deployment clean package` command from the top level of the repo


