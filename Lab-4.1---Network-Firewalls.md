# Thomsen Tech Journal

## Stated Goal of the Assignment

This week we will cover zone based network firewalls.  We will secure access to web01 from the WAN and establish positive security controls between zones on fw01 and fw-mgmt.  This module is key to this course and a successful performance on the upcoming assessment.


In this lab we are going to shut down and then manage traffic between the LAN, DMZ,WAN and MGMT Networks.  The initial configuration of fw01 will be illustrated in detail, but you will need to use that information to configure fw-mgmt.



## Useful Commands 
**List out any commands that were used or found to be helpful during the process.**



## Steps from the Process
**Document any notes that were taken while working on the assignment.**

Please refer to the lab documentation, as well as the submission documentation, linked below. 

- [LabDoc4.1](https://github.com/dthomsen116/SEC-350/blob/main/Lab_Docs/Lab%204.1%20-%20Network%20Firewalls%201.pdf)

- [SubDoc4.1](https://github.com/dthomsen116/SEC-350/blob/main/Submission_Docs/Thomsen_4.1%20-%20Network%20Firewalls.pdf)

## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

- **Checking Pre-reqs for the Lab:**

> - rw01 can ping web01 via its static route, rw01 can browse to web01

> ![image](https://user-images.githubusercontent.com/71229951/217012899-42e62404-0048-44cc-a6a6-125b3ceaee28.png)


> - wks01 can browse web01

> ![image](https://user-images.githubusercontent.com/71229951/217015121-9078f836-cb69-4149-b47f-68cef8cae893.png)


> - wks01 can browse wazuh 

> ![image](https://user-images.githubusercontent.com/71229951/217015191-f05af407-84b5-4811-9f55-16718347377f.png)


> - web01 can ping wazuh

> ![image](https://user-images.githubusercontent.com/71229951/217015367-7c0756e8-3773-49b3-bdf6-314be41c93b7.png)

- **After Firewall Rules: Double check it works with a failed ping and find it logged**

> ![image](https://user-images.githubusercontent.com/71229951/217017963-0a5d4c7d-1986-4b70-930f-2dc4b9d561d0.png)

> ![image](https://user-images.githubusercontent.com/71229951/217019132-bddd69cd-4b7b-4034-8f6d-c7a841924850.png)



## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

N/A

## Resolutions
**If any issues were solved, list out the resolutions for each problem.**

N/A

## Further Questions
**List out any questions that arose while working on the assignment.**

N/A
