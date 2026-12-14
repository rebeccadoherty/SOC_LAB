# Sysmon & Forwarders Setup

## Splunk Forwarder

Step 1: With the Ubuntu VM and Splunk running, I checked that the Ubuntu VM could reach my device using the device's lab address 192.168.56.2. I also checked all network interfaces and their IPv4 addresses. The ping was successful and all interfaces are showing up correctly.

![Ubuntu VM Storage Configuration](../screenshots/ubuntu-ping.png)
![Ubuntu VM Storage Configuration](../screenshots/ubuntu-ip-check.png)

Step 2: I then navigated to splunk.com to download the Splunk Universal Forwarder for Linux ARM64. In my MAC terminal, I copied the .tgz file to the Ubuntu VM over SSH.

![Splunk Forwarder File Transfer](../screenshots/ubuntu-forwarder-transfer.png)

Step 3: Next, I unpacked the .tgz file and started the Splunk forwarder in the Ubuntu VM terminal using the commands below. I then created an account for the Splunk forwarder using the user admin1 and a new password. I ran into an error unpacking the .tgz, which is explored in the link below.

- sudo tar -xzf ~/splunkforwarder-*.tgz -C /opt
- sudo /opt/splunkforwarder/bin/splunk start --accept-license

![Splunk Forwarder File Transfer](../screenshots/ubuntu-forwarder-login.png)

[TAR File Start Error](/TROUBLESHOOTING/01-splunkforwarder.txt)

Step 4: In order to set up the forwarder and point it at Splunk on my device, I stopped Splunk on my device and the Ubuntu VM. I then used the command /opt/splunkforwarder/bin/splunk enable boot-start to allow the Splunk forwarder to start on boot. 

Step 5: set up add forwarder and add monitors. then start splunk again on mac and VM.

Step 6: 

## Sources

- https://community.splunk.com/t5/Getting-Data-In/What-are-the-ports-that-I-need-to-open/m-p/62934
- https://community.splunk.com/t5/All-Apps-and-Add-ons/How-do-I-configure-a-Splunk-Forwarder-on-Linux/m-p/72078