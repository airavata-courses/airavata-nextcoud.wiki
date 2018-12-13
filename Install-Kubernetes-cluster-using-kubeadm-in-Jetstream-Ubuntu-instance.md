# Install Kubernetes Cluster using kubeadm
Follow this documentation to set up a Kubernetes cluster on __Ubuntu__ Virtual machines.

This documentation guides you in setting up a cluster with one master node and one worker node.

## Assumptions
|Role|FQDN|IP|OS|RAM|CPU|
|----|----|----|----|----|----|
|Master|kmaster.example.com|149.165.156.133|Ubuntu 18.04|2G or more|>2|
|Slave|kslave.example.com|149.165.157.53|Ubuntu 18.04|1G or more|>1|

## On both Kmaster and Kworker
Perform all the commands as root user unless otherwise specified
### Pre-requisites
##### Update /etc/hosts
So that we can talk to each of the nodes in the cluster
```
cat >>/etc/hosts<<EOF
149.165.156.133 kmaster.example.com kmaster
149.165.157.53  kslave.example.com  kslave
EOF
```
##### Install, enable and start docker service
Use the Docker repository to install docker.
> If you use docker from Ubuntu OS repository, the docker version might be old to work with Kubernetes v1.13.0 and above
```  

Install docker if not already installed:
  
# sudo su
# apt-get update 
# apt-get install -y docker.io

systemctl enable docker
systemctl start docker
```
##### Disable SELinux
```
setenforce 0
sed -i --follow-symlinks 's/^SELINUX=enforcing/SELINUX=disabled/' /etc/sysconfig/selinux
```
##### Disable Firewall
```
systemctl disable firewalld
systemctl stop firewalld
```
##### Disable swap
```
sed -i '/swap/d' /etc/fstab
swapoff -a
```
##### Update sysctl settings for Kubernetes networking
```
cat >>/etc/sysctl.d/kubernetes.conf<<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system
```
### Kubernetes Setup
##### Add repository
```
# apt-get update && apt-get install -y apt-transport-https curl
# curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
# cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb http://apt.kubernetes.io/ kubernetes-xenial main
EOF
# apt-get update
```
##### Install Kubernetes
```
# apt-get install -y kubelet kubeadm kubectl 
```
##### Enable and Start kubelet service
```
systemctl enable kubelet
systemctl start kubelet
```
## On kmaster
##### Initialize Kubernetes Cluster
```
kubeadm init --apiserver-advertise-address=172.42.42.100 --pod-network-cidr=192.168.0.0/16
```
##### Copy kube config
To be able to use kubectl command to connect and interact with the cluster, the user needs kube config file.

In my case, the user account is prashant
```
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
##### Deploy Calico network
This has to be done as the user in the above step (in my case it is __prashant__)
```
$ kubectl apply -f https://docs.projectcalico.org/v3.0/getting-started/kubernetes/installation/hosted/kubeadm/1.7/calico.yaml
```
##### Cluster join command
```
kubeadm token create --print-join-command
```
## On Kworker
##### Join the cluster
Use the output from __kubeadm token create__ command in previous step from the master server and run here.

## Verifying the cluster
##### Get Nodes status
```
kubectl get nodes -o wide --all-namespaces
```
##### Get component status
```
kubectl get cs
```
##### Useful commands

```
To check the version: kubectl version --short  
Delete a pod: kubectl delete pod xxx --now 
Describe an Ingress: kubectl describe ingress  
Display Ingress: kubectl get ingress  
Display Service: kubectl get svc

**kubectl expose deployment nginx-deployment --type=LoadBalancer --name=my-service**
**kubectl get replicasets**
**kubectl get deployments nginx-deployment**
**kubectl run nginx-deployment --replicas=5 --labels="run=load-balancer-nginx" --image=nginx  --port=8080**
**watch -n 10 kubectl get deployment,svc,pods,pvc,pv,ing**

Restart the kubelet:  
systemctl daemon-reload && systemctl restart kubelet
systemctl enable kubelet && systemctl start kubelet

kubectl proxy --address 0.0.0.0 --accept-hosts '.*'

kubeadm init --apiserver-advertise-address=149.165.156.204 --pod-network-cidr=10.224.0.0/16 --feature-gates=CoreDNS=false
```
