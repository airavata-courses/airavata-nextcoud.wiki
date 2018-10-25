Setting up the airavata server in Jetstream cloud instance of CentOS image:

Prerequisites
A new clean slate Centos07 Server/VM/Container. 
Install firewallD and restart the server once.
If the vm is behind a firewall open TCP ports: 443, 3306, 8008, 8080, 8962 and 9930.
ANAME (This is the URL of your gateway, if not you can also use the server IP address) pointed to above server IP address.
Less secure (e.g.: Allow less secure apps-ON) email account to receive job emails.

Ansible Installation
In your local machine (not VM) clone airavata from git.
git clone https://github.com/apache/airavata.git 
Download and install the latest version of Python 3.6. Refer https://www.python.org/downloads/ or use your system's package manager.
Create a virtual environment in this directory
cd airavata/dev-tools/ansible
python3.6 -m venv ENV
Source the environment (you'll need to do this each time before using ansible commands)
source ENV/bin/activate
Install ansible and any other dependencies.
pip install -r requirements.txt

For more info: https://github.com/apache/airavata/blob/master/dev-tools/ansible/README.md 

Host Configuration
After the clone of airavata code,
cd airavata/dev-tools/ansible/inventories/standalone
Inside the ‘standalone’
Edit the ‘host’ file. In this add the IP address of your VM to each server.
You require root access to this vm and add root as the ansible_user




Variable Configuration
Airavata Variable Configuration
NOTE: You can run with the provided default values for given variables or change them to your preference.
Configuration File: /Users/~/airavata/dev-tools/ansible/inventories/standalone/group_vars/all/vars.yml 
Variable
Instruction
Database Variables
db_user:
Provide a database username
db_password:
Provide a password for above database user
mysql_root_password:
Provide the password for database root user
RabbitMQ Variables
rabbitmq_user: 


Provide the rabbitmq username
rabbitmq_password: 
Provide a password for above rabbitmq user
API Server Variables
iam_server_super_admin_username: 
Keycloak super tenant username
iam_server_super_admin_password: 
Password for above Keycloak super tenant user
Registry Related Variables
default_registry_user: 
Gateway admin username.
default_registry_password: 
Gateway admin password.
Credential Store and Keycloak Variables
keystore_passwd:
This is the password required for keystore creation. Keystore contains private key and self signed certificate to establish ssl connections.
client_truststore_passwd:
This is the password required for trustore creation. Truststore contains the same above self signed certificate for secure client connections.
cred_keystore_passwd:
This is used for symmetric key generation which is used for encrypt sensitive data in database.
Monitoring Variables


monitor_email_address:
This is the email for job submission monitoring. Using a non-personal gmail is advised.
monitor_email_password:
This is the password of above email account.

PGA Variable Configuration
Configuration File:/Users/~/airavata/dev-tools/ansible/inventories/standalone/group_vars/pga/vars.yml 
Variable
Instruction
Keycloak Related Variables
admin_username:


This is the default_registry_user: in above Variable Configuration
admin_password:
This is the default_registry_password: in above Variable Configuration
oauth_client_secret:
This is the secret copied from keycloak. You would obtain this after Keycloak Configuration
gateway_data_store_resource_id:
Leave with ‘CHANGEME’
gateway_data_store_ssh_public_key:
Line commented until initial PGA configuration
Portal related variables
admin_emails: 
Provide the emails of the gateway admins. They would receive emails when users create gateway accounts.
portal_email_username: 
Email address which would be used to send emails to gateway users.
portal_email_password: 
Password of the above portal email account.
portal_title:
Title to the gateway portal. E.g.: Airavata Gateway


Key Generation
Keycloak Key Generation
Navigate to standalone directory in airavata
cd airavata/dev-tools/ansible/inventories/standalone/
Create directory files
Inside the files, generate the keystore using command given. Run this from your local console.
keytool -genkey -keyalg RSA -alias selfsigned -keystore keystore.jks -storepass password -validity 360 -keysize 2048
The highlighted is the password you gave in keystore_passwd: in above Variable Configuration
Answer the questions prompted.
NOTE: For What is your first name and last name? What is the name of your organizational unit? and What is the name of your organization? Provide the IP address of the server/container/VM for installation.

For given, just enter.
Enter key password for <selfsigned>
		(RETURN if same as keystore password):
Run
keytool -importkeystore -srckeystore keystore.jks -destkeystore airavata.jks -deststoretype pkcs12
For prompted passwords, provide the above keystore_passwd: in Variable Configuration
Your airavata/dev-tools/ansible/inventories/standalone/files should have two files, airavata.jks and keystore.jks
Remove file keystore.jks

Airavata Key Generation
In airavata/dev-tools/ansible/inventories/standalone/files run
keytool  -export -alias selfsigned -file root.cer -keystore airavata.jks -storepass password
keystore_passwd: in Variable Configuration is given as the highlighted
keytool -import -alias mykey -file root.cer -keystore client_truststore.jks -storepass password
client_truststore_passwd: in Variable Configuration is given as the highlighted.
Provide yes to Trust this certificate? [no]: 
Remove file root.cer

Airavata Key Store Generation
In airavata/dev-tools/ansible/inventories/standalone/files run
keytool -genseckey -alias seckey -keyalg AES -keysize 128 -storetype jceks -keystore cred_store.jks -storepass 123456
Cred_keystore_passwd: in Variable Configuration is given as the highlighted
For given, just enter.
Enter key password for <seckey>
			(RETURN if same as keystore password):



Database Installation
Navigate to airavata/dev-tools/ansible/
Execute ansible-playbook -i inventories/standalone database.yml


Keycloak Installation
Navigate to airavata/dev-tools/ansible
Execute ansible-playbook -i inventories/standalone keycloak.yml --tags="standalone"

Keycloak Configuration
Refer Keycloak configuration.

Airavata+RabbitMQ+Zookeeper  Installation
Navigate to airavata/dev-tools/ansible
Execute ansible-playbook -i inventories/standalone airavata.yml
PGA Installation
Navigate to airavata/dev-tools/ansible
Execute ansible-playbook -i inventories/standalone pga.yml

PGA Configuration
PGA URL: http://<pga-host>:8008/
Login with admin_usernameand admin_password in PGA Variable Configuration
Add your compute resources & storage resource. Refer http://airavata.readthedocs.io/en/latest/user-documentation/admin-tutorials/#Resources 
Generate a credential store token. Refer http://airavata.readthedocs.io/en/latest/user-documentation/admin-tutorials/#Secure 
Add gateway preferences for compute resources and storage resource in Admin Dashboard → Gateway Management
Add the key to airavata/dev-tools/ansible/inventories/standalone/group_vars/pga/vars.yml gateway_data_store_ssh_public_key:
Execute ansible-playbook -i inventories/standalone pga.yml
Add the generated key to your authorized_j=keys file on compute resource login.
Add you application in Admin Dashboard → App Catalog. Refer Adding an Application
Submit a test job, Your email account provided in monitor_email_address: will receive job notifications.
 Add that email to /home/pga/master-deployment/gfac-instance/apache-airavata-server-0.17-SNAPSHOT/bin/gfac-config.yaml under the applicable job scheduler type.
Restart the gfac server. 
Stop gfac server: ./airavata-server-stop.sh -f gfac
Start gfac server: ./airavata-server-start.sh -d gfac

Troubleshoot
Httpd server stop 
This could happen. At such times login to the server hosting the pga.
Check the status with service httpd status as root user
Status will show as INACTIVE
Start the service service httpd start
Server port blockage issue
This takes place after keycloak installation.
To fix this in the server do a reboot
Mvn could not pick the JAVA HOME
Had to manually set the JAVA HOME, in the centos7 instance (Host for the aiavata+PGA_Rest)
SELinux issue when installing PGA


PGA login is unsuccessful due to Airavata server down (This happens when the VM is restarted)

go to /home/pga/master-deployment/api-orchestrator/apache-airavata-server-<version>-SNAPSHOT/bin and run ./airavata-server-start.sh -d api-orch
go to /home/pga/master-deployment/gfac-instance/apache-airavata-server-<version>-SNAPSHOT/bin and run ./airavata-server-start.sh -d gfac 
