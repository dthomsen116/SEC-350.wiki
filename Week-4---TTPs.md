# 1) Document Notes

## Source: [THREAT ANALYSIS: From IcedID to Domain Compromise](https://www.cybereason.com/blog/threat-analysis-from-icedid-to-domain-compromise)

### Background

Threat Analysis report done by the Cybereason team regarding the IcedID infection, aka BokBot, which was a banking trojan used to steal personal financial information and has been around since at least 2017~.

### Key Observations

- Fast Moving

> - initial infection to lateral movement took less than an hour and the AD domain was compromised in under a day 

- Standardized Attack Flow

> - The attack seemed to follow a routine of commands, theft, and lateral movement, then executing Cobalt Strike on the compromised host. 

- Techniques Borrowed From Other Groups

> - TTPs resembled other attacks from other groups

- Change of Initial Infection Vector

> - 
- Quick Exfiltration 