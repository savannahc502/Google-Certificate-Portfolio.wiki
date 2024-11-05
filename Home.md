# Google Cybersecurity Professional Certificate
I completed the ***Google Cybersecurity Professional Certificate*** between June 2024 and November 2024. Coursera estimates that the course takes about ***166 hours*** to complete. I was awarded a ***scholarship from the Women in Cybersecurity (WiCyS)*** organization to complete the program. This wiki is a ***portfolio*** demonstrating my security education, skills, and knowledge acquired from the experience. 

![image](https://github.com/savannahc502/SavC-Google-Certificate-Portfolio/assets/113316987/9c2bd3de-baf6-44cf-9f1b-c4cf5c24b797)

_Image from Google Coursera_

***
# 1. Foundations of Cybersecurity
The first course of this program provided an overview of cybersecurity terminology, vulnerabilities, frameworks, and tools. The material was similar to what I learned in my ***Cybersecurity Fundamentals***, ***Network Protocols***, and ***System Fundamentals*** classes I took my first year at Champlain College.

Topics Covered:
* Security incidents' impacts on business operations
* Understanding entry-level cybersecurity analyst responsibilities 
* CISSP eight security domains.
* Security domains, frameworks, and controls identification 
* Cyberethics 
* Common cybersecurity tools overview 

***
# 2. Play It Safe: Manage Security Risks
The second course of this program provided materials to study various cybersecurity frameworks and tools that are used in the industry to mitigate risk and protect information. 
* Frameworks: CISSP's eight security domains, CIA Triad, NIST Frameworks
* Security Audits: Common internal elements, principles, and implementation of frameworks
* Security Tools: SIEM dashboards & Logs, Vulnerability Scanners, and IDS 
  - The course provided simulated, interactive SIEM dashboards to practice identifying threats in SIEM logs
* Playbooks: Their purpose and how to utilize them to identify threats, risks, and vulnerabilities 

## Portfolio Item: Security Audit
Module two of this course provided a practice scenario and risk assessment so that I could complete a security audit checklist (utilizing the template provided in the course). I summarized the security control and compliance gaps at the end of the checklist. 
* [Savannah C's Portfolio Controls and Compliance Checklist.pdf](https://github.com/user-attachments/files/15906933/My.Portfolio.Controls.and.Compliance.Checklist.pdf)

***
# 3. Connect and Protect: Networks and Network Security
The second course of this program provided materials and activities to study networks and security measures used in the industry to mitigate risk and protect information. Topics covered include:
* Structure of a network
* Network Protocols
* Network Attacks
* Security Hardening

## Activity: Analyze Network Attacks
I was given a fictional cybersecurity scenario and completed an incident report. To complete the report, I had to read a provided _**Wireshark TCP/HTTP log**_ and complete a short incident report. 
* [Analyze Network Attacks Incident Report.pdf](https://github.com/user-attachments/files/16642461/Analyze.Network.Attacks.Incident.Report.pdf)

## Activity: Apply OS Hardening Techniques
I was given a fictional cybersecurity scenario and completed an incident report. To complete the report, I had to read a provided _**tcpdump log**_ and complete a short incident report. 
* [Cybersecurity Incident Report Apply OS Hardening Techniques.pdf](https://github.com/user-attachments/files/16642930/Cybersecurity.Incident.Report.Apply.OS.Hardening.Techniques.pdf)

## Portfolio Item: NIST Cybersecurity Framework & Incident Reporting
The third portfolio item of this course required me to analyze a fictional network incident using the NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover) to create a brief cybersecurity incident report
* [Portfolio Activity #3: Network Incident Report.pdf](https://github.com/user-attachments/files/16643116/Portfolio.Activity.3.pdf)

***
# 4. Tools of the Trade: Linux and SQL
Course four provided an overview of operating systems and their relationship to applications & hardware. Additionally, I completed labs and readings on the Linux OS/CLI and used SQL to query databases. 

## Portfolio Item: File Permissions in Linux
The fourth portfolio item of the course required a demonstration of basic Linux commands. I have worked with Linux commands before and completed similar, more detailed versions of the assignment in a previous class. Therefore, I have included two exemplar lab assignments as my portfolio items. 
* [SYS 255 Linux Commands Assignment](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Linux-Assignment)
* [SYS 255 Linux File Permissions](https://github.com/savannahc502/SavC-TechJournal-SYS255/wiki/SYS-255-Linux-File-Permissions)

## Portfolio Item: Apply Filters to SQL Queries
Similar to the previous portfolio item, I have worked with SQL databases and queries before and completed similar, more detailed versions of the assignment in a previous class. Therefore, I have included two exemplar lab assignments as my portfolio items. These were completed in my [SEC-260 Web and App Security](https://github.com/savannahc502/SavC-TechJournal-SEC260) class.
* [Create MySQL Database](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Create-MySQL-Database)
* [MYSQL and PHP Integration Lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/MySQL-and-PHP-Integration-Lab)
* [MYSQL Prepared Statements Lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/MySQL-Prepared-Statements-Lab)


***
# 5. Assests, Threats, and Vulnerabilities
Course five of this program covered the interconnected nature of assets, threats, and vulnerabilities. I also completed labs to practice classic cipher encryption/decryption. 

## Activity: Classify the Assets Connected to a Home Network
Given a fictional scenario of a business owner who needs to catalog all devices on his home network, my objective was to identify and classify three potential assets. Coursera completed the first three assets. 
* [Asset Classification Spreadsheet.pdf](https://github.com/user-attachments/files/17130441/Activity_.Classify.the.Assets.Connected.to.a.Home.Network.-.Sheet1.pdf)

## Activity: Score Risks Based on their Likelihood and Severity
Given a fictional business operation scenario, I completed a simplified risk assessment by evaluating vulnerabilities by their likelihood and severity. Coursera provided the template -- I completed the likelihood, severity, and priority categories. 
* [Risk Assessment Practice.pdf](https://github.com/user-attachments/files/17130935/Activity_.Score.Risks.Based.on.their.Likelihood.and.Severity.pdf)

## Activity: Determine Appropriate Data Handling Practices
Given a fictional incident summary, I had to determine the issues that contributed to the incident and how the principle of least privilege could have prevented it. Coursera provided the template, my writing is in green text. 
* [Data Handling and Least Privilege Assessment.pdf](https://github.com/user-attachments/files/17131485/Activity_.Determine.Appropriate.Data.Handling.Practices.pdf)

## Lab Activity: Decrypt and Encrypted Message
In this lab I used basic Linux commands to decrypt a file that was hidden using a ceasar cipher file. Below are the commands I had to learn and run to compelte the task. 
```
ls /home/analyst
cat README.txt # reading the file
cd caesar # switch directories
ls -a # shows hidden files
cat .leftShift3
cat .leftShift3 | tr "d-za-cD-ZA-C" "a-zA-Z" # ceasar chiper shift 
cd ~ # return to home directory
cd /home/analyst
openssl aes-256-cbc -pbkdf2 -a -d -in Q1.encrypted -out Q1.recovered -k ettubrute  # decryption line found in the ceasar chiper file
ls
cat Q1.recovered
```

While I have used OpenSSL in more complex ways before, it's always interesting to play around with it on fun activities like this. 

## Activity: Create and Compare Hash Values
In this lab, I used a series of Linux commands to generate hash values of two files with seemingly same content and compared them to prove they were different. 

```
ls
cat file1.txt
cat file2.txt #both files appear to have the same content

sha256sum file1.txt
sha256sum file2.txt #the hash outputs are different

sha256sum file1.txt >> file1hash
sha256sum file2.txt >> file2hash #save the hash outputs 

cat file1hash
cat file2hash # #read the hash output files

cmp file1hash file2hash #The output of the cmp command indicates that the hashes differ at the first character in the first line. 
```

## Portfolio Item: Vulnerability Assessment
I have performed vulnerability assessments for my [Information Assurance](https://github.com/savannahc502/SavC-TechJournal-SEC345/wiki) class before, and I have practiced using frameworks such as the NIST-800. 

***
# 6. Sound the Alarm: Detection and Response


***
# 7. Automate Cybersecurity Tasks with Python


***
# 8. Put It to Work: Prepare for Cybersecurity Jobs