## VirtualBox Setup

Note: As I have previously downloaded VirtualBox for another project, there are no installation steps for this part of the process. This merely shows the setup of the VMs.

# Network Setup - Ubuntu VM

Step 1: After opening VirtualBox, I navigated to the Network icon in the tool bar on the left. I then created a Host-only network.
	![Host-only Network Creation](../screenshots/host-only-network-creation.png)

Step 2: I then downloaded the Ubuntu ISO so that I could install Ubuntu onto the VM's virtual disk.

Step 3a: I then created a new VM in VirtualBox named linux-victim. This will serve as the Ubuntu machine that will later be attacked. I configured the VM with the following settings:
	- ISO Image: Ubuntu ARM64 ISO
	- Unchecked Proceed with Unattended Installation
	- Memory: 4096 MB
	- CPUs: 2
	- Disk Size: 40 GB

Step 3b: The Ubuntu server only requires about 1-2 GB, but we opt for 4096 MB since we will have a log forwarder, web server, and a database. As for the disk, Ubuntu will only use about 5-8 GB. The rest of the disk is used for updates, logs, and the web app.

![Ubuntu VM Creation](../screenshots/ubuntu-VM-creation.png)

Step 4: With the first adapter attached to NAT, the VM is able to access the Internet in order to download updates and the Splunk forwarder. The second adapter I attached to the host-only network I created previously so that the VM is on a private network with my device and my other VMs, which will keep any of my simulated attacks from affecting my actual network and allows logs to go to Splunk.

Step 5: Then, the Ubuntu VM can be started with a GUI. The following are the configuration settings for the VM I used:
	- Set the language as English.
	- Choose the Ubuntu Server as the base for the installation.
	- The interfaces the server will use to communicate with other machines are already configured.
	- No proxy is required.
	- Use an entire disk and set up the disk as an LVM group. Do not encrypt the LVM group with LUKS. 

![Ubuntu VM Storage Configuration](../screenshots/ubuntu-VM-storage-config.png)

Step 6: In profile configuration, I set the name for my user, my server name, username, and password. For my name I have chosen admin user and for my username I have chosen admin_user. I then chose a password for this user.

![Ubuntu VM Profile Configuration](../screenshots/ubuntu-VM-profile-config.png)

Step 7: I then installed OpenSSH server package to enable secure remote access to my server.

Step 8: After configuring, I rebooted the VM and removed the disk from the virtual drive to prevent the VM from booting into the installer again instead of the installed system.

Step 9: I am then asked for my login and am able to login successfully with my username (admin_user) and my password.

![Ubuntu VM Login](../screenshots/ubuntu-VM-login.png)

Step 10: Next, I used the command sudo apt update && sudo apt upgrade -y to install all the newer versions of the software already on the Ubuntu VM.

Step 11: Then, I was able to use the ip a command to check all the network interfaces on the VM as well as their addresses. Both the adapters (NAT and host-only) seem to be working as both IP addresses appear in the results.

Step 12: To be able to revert to the "default" VM, I then created a snapshot of the Ubuntu VM called baseline-ubuntu by powering off the VM (sudo shutdown now) and navigating to the Snapshots tab in VirtualBox. 

![Ubuntu VM Baseline Snapshot](../screenshots/baseline-ubuntu-snapshot.png)

Step 13: To test that my baseline snapshot is working properly, I will use the test from the Ubuntu Snapshot Tutorial linked in the Sources section of this page. I first installed the hello package using the command: sudo apt install hello.

![Ubuntu VM Baseline Snapshot](../screenshots/ubuntu-hellopkg-install.png)

Step 14: To test successful package installation, I used the command: hello. This prints the message "Hello World!", indicating success.

![Ubuntu VM Baseline Snapshot](../screenshots/hellopkg-test.png)

Step 15: I then created a subdirectory in the home directory and a file called helloworld.txt to  containing the message "Just installed hello package." to later verify that my snapshot can properly restore any user files created.

![Ubuntu VM Baseline Snapshot](../screenshots/helloworld-file.png)

Step 16: I then shut down the Ubuntu VM to take a snapshot called "Hello Package Installed" of the current environment with the new subdirectory and file.

![Ubuntu VM Baseline Snapshot](../screenshots/ubuntu-hellopkg-snapshot.png)

Step 17: After, restarting the Ubuntu VM with the hello package snapshot, I checked to see if the subdirectory and file were still there. Both were there and I checked the time to compare to the snapshot creation to show that they existed after the snapshot creation.

![Ubuntu VM Baseline Snapshot](../screenshots/ubuntu-hellopkg-restore.png)

Step 18: Next, I will have to install the Splunk forwarder on the Ubuntu VM. This procedure can be found in /SOC_LAB/setup/05-sysmon-and-forwarders.md

## Network Setup - Splunk Forwarder in Ubuntu VM

## Sources

- Ubuntu Download: https://ubuntu.com/download/server/thank-you?version=26.10&architecture=arm64&latest=true
- Ubuntu VM Setup: https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#3-install-your-image
- Ubuntu Snapshot Tutorial: https://www.baeldung.com/linux/virtualbox-snapshots