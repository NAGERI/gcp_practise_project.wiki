# Course: Getting Started With Application Development on Google Cloud

## Module: Google Cloud Client Libraries, Google Cloud SDK, and Google Firebase SDK
### App Dev: Setting up a Development Environment v1.1

```
#Task 1: Creating a Compute Engine Virtual Machine Instance
gcloud beta compute --project=qwiklabs-gcp-00-c1538b5b0e4c instances create dev-instance --zone=us-central1-a --machine-type=n1-standard-1 --subnet=default --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=776119612277-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/cloud-platform --tags=http-server --image=debian-9-stretch-v20200805 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=dev-instance --reservation-affinity=any

gcloud compute --project=qwiklabs-gcp-00-c1538b5b0e4c firewall-rules create default-allow-http --direction=INGRESS --priority=1000 --network=default --action=ALLOW --rules=tcp:80 --source-ranges=0.0.0.0/0 --target-tags=http-server

#Task 2: Install software on the VM instance
sudo apt-get update 
sudo apt-get install git 
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash - 
sudo apt install nodejs

#Task 3: Configure the VM to Run Application Software
node -v #Checking Node version
git clone https://github.com/GoogleCloudPlatform/training-data-analyst #cloning the class repository, 
cd ~/training-data-analyst/courses/developingapps/nodejs/devenv/ #change the working directory
sudo node server/app.js  #Running a simple web server
npm install #installing the Node.js library for Compute Engine
node list-gce-instances.js #Command for running a simple Node.js application that lists Compute Engine instances

```