# Thomsen Tech Journal

## Stated Goal of the Assignment
Time is not recorded consistently across all of our systems.  You will note very quickly that none of your systems record the timezone within the syslog entry.  Without this data it is very hard to develop a cohesive timeline for events that span multiple log sources and multiple time zones.  We are going to fix this.

## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**

`whattimeisit`
> displays time of the specified system

`vim /etc/rsyslog.conf`
> Edits the config for the rsyslog service


## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1. Edit the rsyslog on rw01 to comment out the timestamp format. Reset the rsyslog service, and send logger messages before and after to see the change.

2. SSH in and edit the rsyslog on web01 to comment out the timestamp format. Reset the rsyslog service, and send logger messages before and after to see the change.

3. SSH in and edit the rsyslog on fw01 to comment out the timestamp format. Reset the rsyslog service, and send logger messages before and after to see the change.


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Create a Tech Journal page on time settings for various operating system logs, you can start with ubuntu and rocky linux.  How do you enhance the logs so that time stamp information is captured?

- The method used in the lab to enhance the time settings is to edit the rsyslog.conf file. We had commented out a line on all of the boxes that had changed the format the time was in so it includes additional information such as the year, date, and time. 


![image](https://user-images.githubusercontent.com/71229951/214095585-fe9481dc-8dc9-4cab-a7c4-ecf6d66969cd.png)

![image](https://user-images.githubusercontent.com/71229951/214095740-9a4fb1b0-00b0-41f7-ad39-aa8fbc6cd990.png)



## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

Must run the logger command again after resetting the rsyslog service.


## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
