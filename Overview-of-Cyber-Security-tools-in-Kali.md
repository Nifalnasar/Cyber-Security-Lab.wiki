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



