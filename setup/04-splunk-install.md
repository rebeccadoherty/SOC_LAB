# Splunk Installation (macOS, Apple Silicon)

## Environment
- Mac: Apple M1 Pro
- Splunk Enterprise

## Installation Steps
1. Navigated to the splunk.com and downloaded Splunk Enterprise .tgz for macOS

2. Extracted using the command: tar -xzf ~/Downloads/splunk-*.tgz -C /Applications

3. Started Splunk using the command: /Applications/splunk/bin/splunk start --accept-license
	
4. Created a user and password in the command terminal
	![Splunk start](Bex/cybersec/SOC_LAB/screenshots/splunk-start.png)
	![Splunk account creation](Bex/cybersec/SOC_LAB/screenshots/splunk-account-creation.png)
	
5. Logged into Splunk at http://127.0.0.1:8000
	![Splunk login](Bex/cybersec/SOC_LAB/screenshots/splunk-login.png)
	![Splunk homepage](Bex/cybersec/SOC_LAB/screenshots/homepage.png)

6. Made sure the receiving port 9997 is still enabled by going to Settings, then Forwarding and receiving, then checking which port is under the Configure receiving section. When I navigated to this page, there was no port listed, so I added the default port 9997 for Splunk forwarders.
	![Splunk forwarding page](Bex/cybersec/SOC_LAB/screenshots/splunk-forwarding-page.png)
	![Splunk added port](Bex/cybersec/SOC_LAB/screenshots/splunk-added-port.png)

## Sources

- https://community.splunk.com/t5/Getting-Data-In/What-are-the-ports-that-I-need-to-open/m-p/62934
