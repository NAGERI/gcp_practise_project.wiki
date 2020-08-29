# GCP Practice Project
## Course: Essential Google Cloud Infrastructure: Foundation

### Module: Virtual Networks
    VPC Networking
```
#Task 1. Explore the default network
#View the subnets
gcloud compute networks list

#View the routes
gcloud compute routes list

#View the firewall rules
gcloud compute firewall-rules  list 

#Create an auto mode VPC network with firewall rules

gcloud compute networks create mynetwork --project=qwiklabs-gcp-01-607b9cd16417 --subnet-mode=auto --bgp-routing-mode=regional

gcloud compute firewall-rules create mynetwork-allow-icmp --project=qwiklabs-gcp-01-607b9cd16417 --network=projects/qwiklabs-gcp-01-607b9cd16417/global/networks/mynetwork --description=Allows\ ICMP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=icmp

gcloud compute firewall-rules create mynetwork-allow-internal --project=qwiklabs-gcp-01-607b9cd16417 --network=projects/qwiklabs-gcp-01-607b9cd16417/global/networks/mynetwork --description=Allows\ connections\ from\ any\ source\ in\ the\ network\ IP\ range\ to\ any\ instance\ on\ the\ network\ using\ all\ protocols. --direction=INGRESS --priority=65534 --source-ranges=10.128.0.0/9 --action=ALLOW --rules=all

gcloud compute firewall-rules create mynetwork-allow-rdp --project=qwiklabs-gcp-01-607b9cd16417 --network=projects/qwiklabs-gcp-01-607b9cd16417/global/networks/mynetwork --description=Allows\ RDP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network\ using\ port\ 3389. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=tcp:3389

gcloud compute firewall-rules create mynetwork-allow-ssh --project=qwiklabs-gcp-01-607b9cd16417 --network=projects/qwiklabs-gcp-01-607b9cd16417/global/networks/mynetwork --description=Allows\ TCP\ connections\ from\ any\ source\ to\ any\ instance\ on\ the\ network\ using\ port\ 22. --direction=INGRESS --priority=65534 --source-ranges=0.0.0.0/0 --action=ALLOW --rules=tcp:22

#Create a VM instance in us-central1
gcloud beta compute --project=qwiklabs-gcp-01-607b9cd16417 instances create mynet-us-vm --zone=us-central1-c --machine-type=n1-standard-1 --subnet=default --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=297531843720-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --image=debian-9-stretch-v20200805 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=mynet-us-vm --reservation-affinity=any

#Create a VM instance in europe-west1
gcloud beta compute --project=qwiklabs-gcp-01-607b9cd16417 instances create mynet-eu-vm --zone=europe-west1-c --machine-type=n1-standard-1 --subnet=default --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=297531843720-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/devstorage.read_only,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/trace.append --image=debian-9-stretch-v20200805 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=mynet-eu-vm --reservation-affinity=any

#Verify connectivity for the VM instances
#In US VM reach EU VM using internal IP
ping -c 3 10.132.0.2

#Convert the network to a custom mode network

#Create the managementnet network
gcloud compute networks create managementnet --project=qwiklabs-gcp-01-607b9cd16417 --subnet-mode=custom --bgp-routing-mode=regional

gcloud compute networks subnets create managementsubnet-us --project=qwiklabs-gcp-01-607b9cd16417 --range=10.130.0.0/20 --network=managementnet --region=us-central1

#Create the privatenet network
gcloud compute networks create privatenet --subnet-mode=custom && \
gcloud compute networks subnets create privatesubnet-us --network=privatenet --region=us-central1 --range=172.16.0.0/24 && \
gcloud compute networks subnets create privatesubnet-eu --network=privatenet --region=europe-west1 --range=172.20.0.0/20 
gcloud compute networks list 
gcloud compute networks subnets list --sort-by=NETWORK

#Create the firewall rules for managementnet
gcloud compute --project=qwiklabs-gcp-01-607b9cd16417 firewall-rules create managementnet-allow-icmp-ssh-rdp --direction=INGRESS --priority=1000 --network=managementnet --action=ALLOW --rules=tcp:22,tcp:3389,icmp --source-ranges=0.0.0.0/0


#Create the firewall rules for privatenet
gcloud compute firewall-rules create privatenet-allow-icmp-ssh-rdp --direction=INGRESS --priority=1000 --network=privatenet --action=ALLOW --rules=icmp,tcp:22,tcp:3389 --source-ranges=0.0.0.0/0
gcloud compute firewall-rules list --sort-by=NETWORK

#Create the managementnet-us-vm instance
gcloud compute instances create managementnet-us-vm --zone=us-central1-c --machine-type=f1-micro --subnet=privatesubnet-us && \

#Create the privatenet-us-vm instance
gcloud compute instances create privatenet-us-vm --zone=us-central1-c --machine-type=f1-micro --subnet=privatesubnet-us && \
gcloud compute instances list --sort-by=ZONE

#Testing the connections from mynet-us-vm
ping -c 3 104.154.243.118 
ping -c 3 34.78.146.224
ping -c 3 34.68.10.158
ping -c 3


```
