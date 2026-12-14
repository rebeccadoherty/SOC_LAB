# Sysmon & Forwarders Setup

## Splunk Forwarder

Step 1: With the Ubuntu VM and Splunk running, I checked that the Ubuntu VM could reach my device using the device's lab address 192.168.56.2. I also checked all network interfaces and their IPv4 addresses. The ping was successful and all interfaces are showing up correctly.

![Ubuntu VM Storage Configuration](../screenshots/ubuntu-ping.png)
![Ubuntu VM Storage Configuration](../screenshots/ubuntu-ip-check.png)

Step 2: I then navigated to splunk.com to download the Splunk Universal Forwarder for Linux ARM64. In my MAC terminal, I copied the .tgz file to the Ubuntu VM over SSH.

![Splunk Forwarder File Transfer](../screenshots/ubuntu-forwarder-transfer.png)

Step 3: Next, I unpacked the .tgz file and started the Splunk forwarder in the Ubuntu VM terminal using the commands below. I ran into an error unpacking the .tgz, which is explored in the link below.

sudo tar -xzf ~/splunkforwarder-*.tgz -C /opt

sudo /opt/splunkforwarder/bin/splunk start --accept-license

[TAR File Start Error](/TROUBLESHOOTING/01-splunkforwarder.txt)

Step 4: 

## Sources

- https://community.splunk.com/t5/Getting-Data-In/What-are-the-ports-that-I-need-to-open/m-p/62934