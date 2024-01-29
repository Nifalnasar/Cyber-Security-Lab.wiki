## TOOL USED HERE
### ETTERCAP
Ettercap is a comprehensive, open-source network security tool used for analyzing,
monitoring, and manipulating network traffic in a computer network. Originally
developed for Unix-like operating systems, it has since been adapted for Windows
as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing
cybersecurity professionals, penetration testers, and ethical hackers to inspect and
modify data as it passes through a network.

### Familiarization with tool
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/491abb70-d5fe-4240-9677-c4a01c144c15)

So here we set the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

## ARP SPOOFING
ARP spoofing is the process of linking an attacker’s MAC address with the IP
address of a legitimate user on a local area network using fake ARP messages. As
a result, data sent by the user to the host IP address is instead transmitted to the attacker.

### CAUSE OF ATTACK
The main cause of ARP spoofing attacks is the fundamental trust issue within the
Address Resolution Protocol (ARP) itself. ARP is a network communication protocol
that helps devices translate IP addresses, which are easy for humans to remember,
into MAC addresses, which are the unique identifiers used by network devices.

### PREVENTION
We can prevent it by implementing the IDS(Intrusion detection system).
Using the Arp-spoof detecting software.

### PERFORMING THE ATTACK
First we discover all the hosts and choose the target on which we want to perform
Arp spoofing attack.
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/f9404098-7996-4361-98de-e1e600fdba59)

To find the Victim gateway.
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/3a09d031-7f9b-4225-9002-4d00d5baf917)

So here the target is 192.168.21.128 and the target gateway is 192.168.21.2

Then we perform the ARP poisoning attack
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/cd39e571-0c55-4144-9b89-2e0b436c9c93)

Now we can see that we are able to see the traffic.
So our attack is successful.
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/1e972f0c-4363-4467-a57b-4d3543e2fe6f)

### Splunk Logs
![image](https://github.com/Nifalnasar/Cyber-Security-Lab/assets/141356053/dc4b46be-fbf2-4ec9-abe9-7459360862de)
When analyze the splunk reports we can see that http request was successful but
there was no sign of showing arp spoof.
