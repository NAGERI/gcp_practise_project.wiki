# Course: Essential Google Cloud Infrastructure: Foundation
## Module: Virtual Machines
### Working with Virtual Machines 

```
#Task 1: Create the VM
gcloud beta compute --project=qwiklabs-gcp-04-a4e1aabdb53f instances create mc-server --zone=us-central1-a --machine-type=n1-standard-1 --subnet=default --address=34.67.9.37 --network-tier=PREMIUM --maintenance-policy=MIGRATE --service-account=506215754375-compute@developer.gserviceaccount.com --scopes=https://www.googleapis.com/auth/servicecontrol,https://www.googleapis.com/auth/service.management.readonly,https://www.googleapis.com/auth/logging.write,https://www.googleapis.com/auth/monitoring.write,https://www.googleapis.com/auth/trace.append,https://www.googleapis.com/auth/devstorage.read_write --tags=minecraft-server --image=debian-9-stretch-v20200805 --image-project=debian-cloud --boot-disk-size=10GB --boot-disk-type=pd-standard --boot-disk-device-name=mc-server --create-disk=mode=rw,size=50,type=projects/qwiklabs-gcp-04-a4e1aabdb53f/zones/us-central1-a/diskTypes/pd-ssd,name=minecraft-disk,device-name=minecraft-disk --reservation-affinity=any

#Task 2: Prepare the data disk
#Create a directory and format and mount the disk
#Formarting the disk
#mount the disk,
sudo mkdir -p /home/minecraft 
sudo mkfs.ext4 -F -E lazy_itable_init=0,\
lazy_journal_init=0,discard \
/dev/disk/by-id/google-minecraft-disk 
sudo mount -o discard,defaults /dev/disk/by-id/google-minecraft-disk /home/minecraft


#Task 3: Install and run the application
#Install the Java Runtime Environment (JRE) and the Minecraft server
sudo apt-get update 
sudo apt-get install -y default-jre-headless 
cd /home/minecraft 
sudo apt-get install wget 
sudo wget https://launcher.mojang.com/v1/objects/d0d0fe2b1dc6ab4c65554cb734270872b72dadd6/server.jar

#Initializing the Minecraft server
sudo java -Xmx1024M -Xms1024M -jar server.jar nogui #Errors- Have to accept EULA Agreement (End User Licensing Agreement) first
sudo ls -l
sudo nano eula.txt #Edit the file from eula=false to eula=true

#Create a virtual terminal screen to start the Minecraft server
sudo apt-get install -y screen 
sudo screen -S mcs java -Xmx1024M -Xms1024M -jar server.jar nogui
```
screen terminal, press Ctrl+A, Ctrl+D.(To detach the screen, created above.)
```
sudo screen -r mcs #To retach the screen, created above.

#Task 4: Allow client traffic
gcloud compute --project=qwiklabs-gcp-04-a4e1aabdb53f firewall-rules create minecraft-rule --direction=INGRESS --priority=1000 --network=default --action=ALLOW --rules=tcp:25565 --source-ranges=0.0.0.0/0 --target-tags=minecraft-server

#Task 5: Schedule regular backups
#Create a globally unique bucket name, and store it in the environment variable YOUR_BUCKET_NAME
#Verify
#create the bucket using the gsutil tool, part of the Cloud SDK
export YOUR_BUCKET_NAME=qwiklabs-gcp-04-a4e1aabdb53f-bucket 
echo $YOUR_BUCKET_NAME 
gsutil mb gs://$YOUR_BUCKET_NAME-minecraft-backup

#Creating a backup script
cd /home/minecraft (SSH in the Terminal)

#Commands to copy into the script
#!/bin/bash
screen -r mcs -X stuff '/save-all\n/save-off\n'
/usr/bin/gsutil cp -R ${BASH_SOURCE%/*}/world gs://${YOUR_BUCKET_NAME}-minecraft-backup/$(date "+%Y%m%d-%H%M%S")-world
screen -r mcs -X stuff '/save-on\n'
sudo chmod 755 /home/minecraft/backup.sh #To make the script executable


#Test the backup script and schedule a cron job
. /home/minecraft/backup.sh #Run in mc-server SSH terminal
sudo crontab -e #open the cron table for editing
#At the bottom of the cron table, paste the following line
0 */4 * * * /home/minecraft/backup.sh

#Task 6: Server maintenance
#Stop mc-server

#Automate server maintenance with startup and shutdown scripts
startup-script-url     https://storage.googleapis.com/cloud-training/archinfra/mcserver/startup.sh
shutdown-script-url 	https://storage.googleapis.com/cloud-training/archinfra/mcserver/shutdown.sh

```