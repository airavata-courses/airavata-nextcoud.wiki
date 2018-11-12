**Process to load balance using High Availability Proxy server (HAProxy)**   
  
In order to test load balancing using HAProxy we need atleast 3 servers. 2 servers will have the nextcloud instances and one server will have the HAProxy installed in it.

**Steps to install nextcloud:**  

I have provided an Ansible script that will create the nextcloud server. We just need to provide the ip address
in the script. you can provide the ip addresses in the inventory of Ansible, we also need to provide the ansible user which should be root and ansible connection which should be ssh:  
_https://github.com/airavata-courses/airavata-nextcoud/blob/prashant_develop/dev-tools/ansible/hosts_

we need to copy the following content in nextcloud.conf file
****
<VirtualHost *:8912>  
ServerAdmin admin@ubuntu  
DocumentRoot "/var/www/html/nextcloud/"  
ServerName [**ip address**]  
ServerAlias ubuntu  
<Directory "/var/www/html/nextcloud/">  
Options FollowSymLinks  
AllowOverride All  
Order allow,deny  
allow from all  
</Directory>
ErrorLog /var/log/apache2/your-domain.com-error_log  
CustomLog /var/log/apache2/your-domain.com-access_log common  
</VirtualHost>  
  
Once the nextcloud server is installed, we need to open the port 8912 on the server where nextcloud is installed.  
Steps to open the port 8912:  
we can open the port in ubuntu machine using firewalld.  
1. sudo apt-get install firewalld  
2. $ sudo systemctl start firewalld  
   $ sudo systemctl enable firewalld  
   $ sudo systemctl status firewalld  
3. $ sudo firewall-cmd --zone=public --add-port=8912/tcp --permanent  
   $ sudo firewall-cmd --reload  
  
We need to change the port from 80 to 8912 in the port.conf file inside /etc/apache2/ports.conf. so that the nextcloud can be accessed using <ip address>:8912  
The above configuration of the nextcloud should be installed in 2 servers.

**Steps to install HAProxy:**  
  
1. sudo apt-get install haproxy -y  
2. Next we need to enable haproxy, go inside /etc/default/haproxy  
    change-> ENABLED=1
3. Edit the configuration file as follows:  
    at the bottom of the file add the following lines:  
       frontend haproxy_in  
               bind *:80  
               default_backend haproxy_http  
       backend haproxy_http  
               balance roundrobin  
               mode http  
               server vm1 149.165.156.59:8912 check  
               server vm2 129.114.16.169:8912 check  
4. You need to take care of the tab formatting.
5. Restart the haproxy;  
     $ sudo service haproxy restart
  
Once the haproxy server is up, then haproxy is ready to provide the load balancing.

       149.165.156.59:8912--  
                            129.114.16.153 -- client  
       129.114.16.169:8912--  

**Once HAProxy is up and running, then we need to add the HAProxy server ip address to the nexcloud's trusted domain**  

We can achieve this by modifying the file--> $ nextcloud/config/config.php:  
 **'trusted_domains' =>**  
  **array (**  
    **0 => '192.168.0.29',**  
    **1 => 'cloud.example.com',**  
  **),**  


