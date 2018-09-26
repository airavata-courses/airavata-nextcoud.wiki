1. Create a new CentOS machine in Oracle virtual box with the help of Airvata vdi.

2. Setting needed to change the inet address of the CentOS machine:
      a) create a new Ethernet adapter in the Global tools of Oracle Virtual box. In the Adapter setting choose
         configure adapter manually IPv4 Address: 192.168.xxx.xxx ( for example: 192.168.57.1) and IPv4 Network 
         mask 255.255.255.0. In the DHCP Server Set Server Address as 192.168.57.2 Server Mask: 255.255.255.0
         Lower address bound: 192.168.57.3 and upper address bound: 192.168.57.254.
      b) enable this Ethernet Adapter.
      c) In the Setting tab, go to Network and Enable Network adapter 1 with Attached to as NAT, and also enable
         the network adapter 2 with Attached to Host-only Adapter and in the name choose the newly created ethernet
         adapter.

3. Once the machine is up, navigate to correct folder: /home/pga/master-deployment/api-orchestrator/apache-airavata- 
   server/bin and run the script.
       
       to run: ./airavata-server-start.sh -d api-orch

       to stop: ./airavata-server-stop.sh -f api-orch

       to restart: systemctl restart httpd.service

4. Check if the machine is up by going to address: 192.168.57.3:8008/