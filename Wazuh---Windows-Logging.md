# Thomsen Tech Journal

## Stated Goal of the Assignment

💡You've worked with Wazuh all semester.  In this lab you are going to install the wazuh agent on your LAN and MGMT based windows system. Please turn off traveler, nginx, and jump.  We will not need them for this module.

## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

N/A

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

### Firewall Rules

**LAN-2-MGMT**

```
rule 10:
add port 55000 for domain adding
```
![image](https://user-images.githubusercontent.com/71229951/230798253-9cc82801-5e9c-4df4-a882-646f6b5dccdf.png)

### [Ports Needed For Adding a Box to a Domain](https://learn.microsoft.com/en-us/troubleshoot/windows-server/identity/config-firewall-for-ad-domains-and-trusts)

```
rule 690:
action accept
add destination ports 123,135,464,49152-65535,389,636,3268,3269,53,88,445
protocol tcp_udp
```

**MGMT-2-LAN**

```
rule 690:
destination port 49152-65535,53
protocol tcp_udp
```

```
TEMP rule 999:
action accept
source address 172.16.200.11
```
## Steps:

### -Install ADDS on MGMT 02

### -Add WKS01 to the domain
> Change DNS, change domain, make A and PTR records

### -Install Wazuh Agent on WKS01

### -Create Rule 999 so MGMT02 can run the agent command as well as `NET START WazuhSvc`

### -Check Wazuh Agent

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

Had some issue with the wazuh agents saying "never connected" . This was due to an early improper config that had led to later issues. I had to go into the wazuh box and manually remove the agent, then restart the service.

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
