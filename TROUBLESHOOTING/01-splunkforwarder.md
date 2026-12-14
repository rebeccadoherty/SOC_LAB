## Splunk Forwarder Troubleshooting

# Issue 1: TAR File Start Error

- Problem Summary: Attempted to start Splunk forwarder, but met with the error sudo: '/splunkforwarder/bin/splunk' : command not found.

![Splunk Forwarder TAR File Transfer Error](../screenshots/ubuntu-forwarder-tar-error.png)

Notes:

- Command used for Splunk forwarder file transfer: sudo tar -xzf ~/splunkforwarder-10.6.2.5-b07ce348d58-linux-arm64.tgz

- Solution: Use the command sudo tar -xzf ~/splunkforwarder-10.6.2.5-b07ce348d58-linux-arm64.tgz -C /opt. Also, delete the files that were accidentally installed inside the admin-user directory.

- Explanation: Without using the flag -C, the files I wanted to transfer were unpacked inside the directory I was currently in (admin-user) instead of /opt. When I wanted to run later commands to start the Splunk forwarder using the file path, it did not work because my file path was wrong as I was using the file path /opt/splunkforwarder/bin/splunk, but the files were in /admin-user/splunkforwarder/bin/splunk.

![Removed Splunk Forwarder Directory](../screenshots/removed-splunk-directory.png)