# Includes GitHub links to similar projects used for inspiration.

## Sources

1. github.com/andcoa/HomeLab: Covers building the VMs, networking them, and setting up Splunk and Sysmon to ingest telemetry. Closest match to your Phase 1.

2. github.com/Cdude1909/Splunk-HomeLab-Automated: A fully automated Splunk lab with a Windows 10 victim and Kali attacker, deployed with Vagrant, including Sysmon, log forwarding, and detection rules. Good if you want to see a working setup, or to automate yours later.

3. github.com/kaitlinmannings/Security_Lab: Best for folder layout. It’s organized into vulnerability reports, detection reports, and incident response playbooks, each playbook going from detection through triage, investigation, response, and lessons learned. It’s still pretty small, so borrow the structure, not the depth.

4. github.com/Rblea97/SOC-Lab: The “advanced” example. A 4-VM lab with Wazuh, 5 validated ATT&CK scenarios, custom detection rules, and Python alert enrichment tooling. It also has a coverage map and auto-generated IR reports. Look at it for ideas on where to take your lab later, not as a starting point.

# From these I got an idea of an architecture diagram that I can put in my README file. I also looked at how they organize their folders. They also included a troubleshooting file and ATT&CK mapping that I included as well.