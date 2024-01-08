# I.Information gathering tools in kali linux.

## High-Level Summary
>With Nmap, security professionals can find live hosts on a network and perform port scanning. This app is helpful for many reasons such as identifying open ports which are vulnerable to attack by hackers, or finding the operating system in use so that vulnerabilities may be exploited.
## Recommendations:
>This Tool is majorly used in port scanning and security audititng
## Methodologies
>Its free utility tool available in kali linux

`nmap -sn 10.0.2.0/24`
>The nmap -sn 10.0.2.0/24 command is used to perform a ping scan (also known as a "ping sweep") on the specified IP address range(no port scan it helps as to speed up the scan against the network)

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/c992b41d-c5e9-435e-a274-b3620bacfa02)

we will be able to find out which all host are up.
>N/A
`nmap 10.0.2.1`

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/c17be40c-a45a-4bdc-8587-440bb2d14f0d)

will be able to understand the port number and the state and service.

`nmap -sV  10.0.2.1'

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/5ded7e5c-c230-48b7-a3fd-f3a4735c1fa1)

will be able to identify the service which is provided to that port.

`sudo nmap -O 10.0.2.1`

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/c8c37b38-6d92-4f89-8a0c-cf2054d9261c)

it used to perform OS fingerprinting on the specified IP address.

`sudo nmap amrita.edu.in -Pn -F -O --osscan-guess`

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/9da80ebe-769d-45da-815a-6ba4f1924fa3)

-Pn: This option skips the host discovery phase. By default, Nmap performs host discovery to determine which hosts are up before scanning. Using -Pn disables this and assumes the target is online.

-F: This option enables a fast scan mode, which scans a reduced number of ports compared to a full scan. It's a quick way to gather basic information about open ports.

-O: This option instructs Nmap to perform OS detection on the target host, attempting to identify the operating system running on the target machine.

--osscan-guess: This option tells Nmap to make an educated guess about the operating system if it cannot determine it with high confidence. It's an additional step to enhance OS detection.

Service Enumeration

## 2. Netcat
### High Level Summary
> Netcat, often abbreviated as "nc," is a versatile and powerful command-line networking tool used for various networking tasks it provides a simple yet effective way to read and write data across network connections using TCP or UDP protocols.
### Recommendations
> Security Considerations: Be aware of the security implications when using Netcat, especially when dealing with remote connections.

> Be Cautious with Backdoors: While Netcat can be used for legitimate purposes, creating backdoors with it for unauthorized access is a security risk.

> Firewall Settings: Check and adjust firewall settings as needed. Some operations with Netcat may require specific ports to be open, and modifying firewall rules may be necessary.

### Methodologies
> Netcat is used for port scanning, file transfer, remote shell access, chat servers, port forwarding, banner grabbing, proxying.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/f8fba3c2-8bac-4be0-9ac5-284442c0c90d)

I was able to chat between two diffrent terminals using the loopback address in the same machine using netcat.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/a38221d3-f5da-404b-8836-ed0ada73974c)

Different functions available in netcat.

Service Enumeration.

> Use Netcat to connect to specific ports on a target machine and gather information about the services running on those ports.

>Example:`nc -v target_host target_port`

## 3.DMitry

High Level Summary

> DMitry is an open-source command-line tool designed for intelligence gathering during the reconnaissance phase of penetration testing or network assessments. It aims to collect as much information as possible about a target domain, including subdomains, IP addresses, network infrastructure, and more.

Recommendations

> Information Gathering Tool through which we can get all basic required information of it.

Methodologies

> DMitry (Deepmagic Information Gathering Tool) is a reconnaissance tool designed for gathering intelligence about a target during network assessments or penetration testing.

`dmitry -i 8.8.8.8`

In this command the 'i' flag perform a whois lookup on the IP address of a host.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/84eb3393-fc12-48ee-86e5-d2904e912671)
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/b1003d5e-f5f7-4a95-822f-5df12b69c259)

`dmitry -w google.com`

Here the 'w' flag perform a whois lookup on the domain name of a host.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/a0b5913e-1ba6-4d81-ab97-cab434bd82d0)

`dmitry -s google.com`

Here the 's' flag Perform a search for possible subdomains

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/4b7a2a3c-69ac-4c80-b780-80e3b2867272)

`dmitry -e google.com'

Here the 'e' flag perform a search for possible email addresses

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/1d4feedb-2603-4fb1-9962-028db2531690)


Service Enumeration

> By this we can get to know which all are live application running on the system

# Vulnerability Analysis Tools

## 1. Legion

High Level Summary

> Legion tool is a super-extensible and semi-automated network penetration testing framework.GUI with panels and a long list of options that allow pentesters to quickly find and exploit attack vectors on hosts. It has the feature of real-time auto-saving of project results and tasks.

Recommendations

> Automatic detection of CVEs (Common Vulnerabilities and Exposures) and CPEs (Common Platform Enumeration).

Methedologies

> Its free utility tool available in kali linux which is GUI Based and also we can customize it.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/a5c744b5-371a-4557-9abf-5e0fc75b4aa4)

we can use the ip address or url check the Vulnerability Analysis

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/d0d45d34-2019-4610-a82c-34701aaa364d)

Several tools will be used for information gathering and find out the cVe(Common Vulnerability and exposure of the url or ip address)

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/f384ff7a-8c47-4b1c-ad37-278418fcdca0)

Host, Port and protocol of the url

Service Enumeration

> N.A.

Penetration

> We can get the information of open ports of host and many more options like auto detecting CVE

## 2. Lynis

High Level Summary

> Lynis is a widely used open-source security auditing tool for Unix and Linux-based systems. It is designed to perform system and security audits to identify potential vulnerabilities and configuration issues.

Recommendations

> Regularly run Lynis, address identified vulnerabilities and implement recommended hardening measures to ensure ongoing security compliance on your Linux system.

Methodologies

> Analyze the pentest report to identify high-priority vulnerabilities and misconfigurations flagged by the testers.

`lynis audit system --forensics --verbose'

Here the 'forensics' flag perform forensics on a running or mounted system and the 'verbose' flag gives a detailed output on screen.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/90911ecb-06ce-406a-90a5-21cf50c1557c)

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/4266d8f2-e715-458b-a8ae-7fad86b052af)

Lynis checks the system for security-related information, such as user accounts, system configurations, file permissions, and network settings. It identifies potential security risks and provides recommendations for improvement.

Service Enumaration
> N.A.

## 3. Nikito

High Level Summary

> Nikto is an open-source web server scanner which performs comprehensive tests against web servers for multiple items.Nikto can check for server configuration items such as the presence of multiple index files, HTTP server options, and will attempt to identify installed web servers and software.

Recommendations

> This Tool is majorly used in port scanning and security audititng

Methodologies

> Its free utility tool available in kali linux

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/b836f499-27b0-465f-a140-11c901b1e487)

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/d2ecc503-ffed-4c91-bc28-9e9b52bb9a1c)

Discovers Hosts, Scanning order and port specification, The detection of service or version and operating system, Scanning Ports.

Service Enumeration

> Nikto performs service enumeration by scanning web servers to identify open ports, extract banners for service identification, and assess configurations, aiding in the discovery of potential vulnerabilities and security risks.

Penetration.

> We can get the information of open ports in that particular domain

# Web Application Analysis Tools

## 1. Burp Suite

High-Level Summary

> Burp Suite is a cybersecurity tool designed for web application security testing. It is help in finds bugs in the websites and is gui based tool.

Recommendations

> It is used to perform security testing in web application and also finding exploits in that surface.

Methodologies

* Proxy: Burp Suite acts as a proxy server between the user's browser and the target web application. It allows the user to intercept and modify the communication between the two, enabling the analysis and manipulation of HTTP requests and responses.
* Intruder: Burp Intruder is a powerful tool for performing automated attacks against web applications. It can be used to test the susceptibility of an application to different types of attacks, such as brute force and parameter tampering.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/b042c7fc-a9df-4609-ab9c-b4bfcea9ecb4)

Using the proxy option with intercept turned on, we can intercept the http get request from the user and modify the request according to our need.

Service Enumeration

> N.A.

## 2. WPScan-(WordPress Scan)

High-Level Summary

> WordPress is known to have many flaws and vulnerabilities. WPScan will scan the WordPress website for its version, plugins, users and also has an in-built password cracker

Recommendations.

> This is used specifically for Websites hosted on WordPress.

Methodologies

> Checking the version of WordPress used and associated vulnerabilities for that version.Checks for database dumps that may be openly accessible.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/8973b199-3812-407f-b441-92db58ee0b15)
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/488d1d24-eaaf-4cac-b85e-636bef2773c8)

Service Enumeration

> N.A.

## 3. WhatWeb

High-Level Summary

> WhatWeb identifies websites. It recognises web technologies including content management systems (CMS), blogging platforms, statistic/analytics packages, JavaScript libraries, web servers, and embedded devices.

Recommendations

> It scans website with aggression level set to 1 -v is for more readablility

Methodologies

> This tool can identify and recognize all the web technologies available on the target website. This tool can identify technologies used by websites such as blogging, content management system, all JavaScript libraries.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/e1035ed3-5ad0-46fe-928f-52ba2e430dab)

Service Enumeration
> N.A.

Penetration

> WhatWeb is responsible for grabbing particular information from the target website. Whatweb works as an information-gathering tool and can identify all the email addresses, SQL errors, technology used in the website.

# Database Management Tools

## 1. SqlMap

High-Level Summary
> Sqlmap is a python based tool; therefore it should operate on any system that supports Python. The purpose of sqlmap is to find and take benefit of SQL injection vulnerabilities in web applications.

Recommendations
> It includes a robust detection engine, numerous specialist features for the ultimate penetration tester, and a wide range of switches that span database fingerprinting, data retrieval from databases, access to the underlying file system, and executing commands on the operating system via out-of-band connections.

Methodologies
> When it detects one or more SQL injections on the target host, the user can choose from a number of options, including performing an extensive back-end database management system fingerprint, retrieving DBMS session user and database, enumerating users, password hashes, privileges, databases, dumping entire or user-specific DBMS table/columns, running his own SQL statement, reading particular files on the file system and more.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/0adb92a7-4876-4e74-9696-cc48f79279e2)

Service Enumeration
> N.A.

Penetration
> By giving DBMS credentials, IP address, port, and a database name, it is possible to connect to the database directly without using SQL injection.

# Password Attack Tools

## 1. Medussa

High-Level Summary
> Medusa is a modular, speedy, and parallel, login brute-forcer. It is a very powerful and lightweight tool. Medusa tool is used to brute-force credentials in as many protocols as possible which eventually lead to remote code execution. It currently has over 21 modules, some of which are: PcAnywhere, POP3, CVS, FTP etc.

Recommendations
> N.A.

Methodologies
> It works on brute force method.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/f1d38772-da74-4040-9807-4245e7c758eb)

Service Enumeration
> N.A.

Penetration
> It uses the wordlist which is available on kali linux and apply brute force method.

## 2. Crunch

High-Level Summary
> In order to hack a password, we have to try a lot of passwords to get the right one. When an attacker uses thousands or millions of words or character combinations to crack a password there is no surety that any one of those millions of combinations will work or not

Recommendations
> This collection of a different combination of characters is called a wordlist. And in order to crack a password or a hash, we need to have a good wordlist which could break the password. So to do so we have a tool in Kali Linux called crunch.

Methodologies
> crunch is a wordlist generating tool that comes pre-installed with Kali Linux. It is used to generate custom keywords based on wordlists. It generates a wordlist with permutation and combination. We could use some specific patterns and symbols to generate a wordlist.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/aca05a74-eaf3-4396-b819-bf6fe19c18f3)

Service Enumeration
> N.A.

Penetration
> It uses the wordlist which is available on kali linux and apply brute force method

## 3. Hash Finder

High-Level Summary
> As the name is it used to identify the type of hashes that is given as input further based on the hash information we can crack hash using any other tools.

Recommendations
> This collection of a different combination of characters is called a wordlist. And in order to crack a password or a hash, we need to have a good wordlist which could break the password. So to do so we have a tool in Kali Linux called crunch.

Methodologies
> It simply suggests type of hash whether its of MD5 or hash

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/e919d062-fa45-4571-bac8-d94fb93bbcd0)

Service Enumeration
> N.A.

Penetration
> N.A

# Wireless attacks Tools

## 1. Wifite

High-Level Summary
> Wifite is a tool to audit WEP or WPA encrypted wireless networks. It uses aircrack-ng, pyrit, reaver, tshark tools to perform the audit.

Recommendations
> This collection of a different combination of characters is called a wordlist. And in order to crack a password or a hash, we need to have a good wordlist which could break the password. So to do so we have a tool in Kali Linux called crunch.

Methodologies
> When cracking the passwords for multiple networks it sorts them based on their signal strength. Packed with a lot of customizing options to improve the effectiveness of the attack. Changes mac address while attacking to make the

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/503426dd-94d7-41b7-b9a0-9becb6fb596f)

Service Enumeration
> N.A.

Penetration
> N.A

## 2. Revear

High-Level Summary
> Reaver is a package that is a handy and effective tool to implement a brute force attack against Wifi Protected Setup (WPS) registrar PINs to recover WPA/WPA2 passphrases. It is depicted to be a robust and practical attack against WPS, and it has been tested against a wide variety of access points and WPS implementations. In today’s time hacking WPA/WPA2 is exceptionally a tedious job.

Recommendations
> Normal Dictionary attack could take days, and still will not succeed. On average Reaver will take 4-10 hours to recover the target AP’s plain text WPA/WPA2 passphrase, depending on the AP. Generally, it takes around half of this time to guess the correct WPS pin and recover the passphrase.

Methodologies
> First we can scan the available networks with airodump-ng and selected one network and we will take the bssid of that network and we will give the input to the reaver and try to brutteforce the password.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/3dbb14f0-af6d-4fab-a484-5ec16fba2bc1)

Service Enumeration
> N.A.

Penetration
> N.A

## 3. Bully

High-Level Summary
> Bully is a new implementation of the WPS brute force attack, written in C. It is conceptually identical to other programs, in that it exploits the (now well known) design flaw in the WPS specification. It has several advantages over the original reaver code. These include fewer dependencies, improved memory and cpu performance, correct handling of endianness, and a more robust set of options.

Reccomendations
> none

Methodologies
> Bully can be used by security professionals and network administrators to assess the security of wireless networks. Specifically, Bully is designed to exploit vulnerabilities in the WPS (Wi-Fi Protected Setup) feature commonly found in routers. WPS is intended to simplify the process of connecting devices to a Wi-Fi network, but some implementations have been found to have security flaws that can be exploited.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/9e4e19fb-dcc9-48fe-95c2-38701f0e1909)

Service Enumeration
> N.A.

Penetration
> N.A

# Reverse Engineering Tools

## 1. Nasm

High-Level Summary
> NASM stands for Netwide Assembler. It's a popular assembler for the x86 architecture used in many Unix-like operating systems, including Linux.

Recommendations
> This tool Nasm very useful when we have understand the machine level language and what it does.

Methodologies
> NASM take assembly language code, which is a low-level programming language that closely maps to machine code, and convert it into machine code or object code that a computer's processor can understand and execute.

![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/9622a9df-a630-45c2-a411-ddbdc2a661df)

