# Thomsen Tech Journal

## Stated Goal of the Assignment
We will spend considerable time both implementing security controls and the means to monitor these controls. An understanding of logging and logging architecture is critical for continuous monitoring.  We will start with traditional syslog servers and later we will leverage host based agents to report events of interest.

## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

`ssh`

- begins a remote session

`wget`

- allows the download of files from a link rather than a yum/apt install 

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. Setting up mgmt01

> mgmt01 should be placed on your LAN w/ appropriate ip

> named admin user/new password

> Install Chrome Remote Desktop

> Make NAT source rules for the LAN as well as additional DNS forwarding enteries

![image](https://user-images.githubusercontent.com/71229951/215357874-b14720fa-b087-4543-9d32-ef6a0fc16ddf.png)

2. Log organization 

> edit the rsyslog.conf and comment out the UDP and TCP rules so a custom rules file can be added. 

> (in the /etc/rsyslog.d/ dir) `wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf` 

> restart rsyslog

3. Web01 Log Auth Events

> modify the sec350-client.conf file to include the line `authpriv.* @172.16.50.5`

> Fail an ssh attempt into web01 then check the logs on log01 in order to see if the new rules had been applied. 

4. fw01 Log Auth Events

> `set system syslog host 172.16.50.5 facility authpriv level info` -> commit and save

> exit vyos and spoof invalid logins

> Check logs to see the failed login attempts

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

- Augment your documentation to include how to change a vyos password

![image](https://user-images.githubusercontent.com/71229951/215357633-81488839-d6ae-438d-afb2-dcb5ef10bd9e.png)


- Include the process to making an RSA KEY pair

> - `ssh-keygen -t rsa` -> makes the key pair

> - `ssh-copy-id user@ip`

> - Make sure permissions are correct and if there are issues restart the box




## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

N/A

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
