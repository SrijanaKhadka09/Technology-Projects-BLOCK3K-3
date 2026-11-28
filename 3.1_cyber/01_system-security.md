# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd
    


<img width="1536" height="2048" alt="WhatsApp Image 2026-11-23 at 23 21 27" src="https://github.com/user-attachments/assets/8472d291-b1b8-47d4-a92d-634ab2ca127c" />









### Questions

1.  How many users exist on the system?


  There are 38 user accounts listed in the /etc/passwd file on the system.









2.  Which accounts appear to be system accounts?


  The system accounts include root, daemon, bin, sys, www-data, nobody, sshd, messagebus, systemd-network, dhcpcd, avahi and polkitd, along with some other service accounts.

  The account team23 appears to be the normal user account.








3.  Why do operating systems create system accounts?


  Operating systems create system accounts to manage background services and perform specific system tasks. These accounts help control access and permissions, improve security and prevent services from needing administrator privileges.









### Reflection

Explain why understanding system users is important for cybersecurity.


  Understanding system users is important for cybersecurity because it helps identify who has access to a computer system and what permissions they have. It also helps identify suspicious or unauthorized accounts that could create security risks. By checking user accounts regularly, administrators can prevent unauthorised access, protect sensitive information and keep the system secure.




## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot


<img width="1536" height="2048" alt="WhatsApp Image 2026-11-23 at 23 21 27 (1)" src="https://github.com/user-attachments/assets/c01eb676-e230-4ba3-8107-6bdc74472e33" />



<img width="1536" height="2048" alt="WhatsApp Image 2026-11-23 at 23 21 27 (2)" src="https://github.com/user-attachments/assets/b2a78e4c-a42b-4c64-bb16-4b17b5752a98" />



<img width="1536" height="2048" alt="WhatsApp Image 2026-11-23 at 23 21 27 (3)" src="https://github.com/user-attachments/assets/19bc7b30-ead7-4fc0-bed9-a062676c231e" />



<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 27 (4)" src="https://github.com/user-attachments/assets/48c9dad4-05c6-4748-8291-b6f70dcb933c" />




### Questions

1.  Which processes are running as `root`?


  Several processes are running as root, including /sbin/init, kthreadd, kworker, systemd-journald, systemd-timesyncd, systemd-udevd, cron, sshd, dbus-daemon and polkitd. These processes help manage the operating system and its services.









2.  Why can processes running as root be dangerous?


  
  Processes running as root can be dangerous because they have administrator privileges and full access to the system. If a process is attacked or misused, it could change system settings, delete important files or damage the operating system.








3.  What could happen if a malicious program ran with root privileges?


   If a malicious program ran with root privileges, it could take control of the computer. It could steal personal information, delete important files, install harmful software or access sensitive data without permission.







### Reflection

What did you learn about system processes and security?


  I learned that system processes run in the background to keep the computer working properly. I also learned that some processes run with root privileges, which gives them full access to the system. It is important to monitor running processes because suspicious processes could be a security threat. Understanding processes helps identify possible risks and protect the computer from cyberattacks.









## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot


<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 28 (1)" src="https://github.com/user-attachments/assets/6140545b-8bba-4657-ba42-8a8eb415c6bb" />





### Questions

1.  Which ports are open?


  The open ports shown in my terminal include:

   TCP: 22, 111, 631 and 5900.


   
   UDP: 111, 5353, 51738 and 53811.


   Some ports appear more than once because the system uses both IPv4 and IPv6. 









2.  Which services appear to be listening?


    The services include:

    Port 22 - SSH(Secure Shell), used for remote access.


    Port 111 - RPC, used for communication between services.


    Port 631 - CUPS, used for printing services.


    Port 5900 - VNC, used for remote desktop access.


    Port 5353 - mDNS, used for discovering devices on a network.







4.  Why might open ports represent a security risk?


     Open ports can represent a security risk because they allow communication between a computer and other devices over a network. If a service running on an  open port has a security weakness, attackers might exploit it to gain unauthorised access, steal information or damage the system.








### Reflection

Explain the relationship between open ports and potential attack
surfaces.


 Open ports are part of a computer's attack surface because they provide possible ways for attackers to communicate with the system. Each open port may have a service running behind it. If that service is not properly secured, attackers could exploit vulnerabilities to access the computer. Therefore, it is important to close unnecessary ports, update services and use firewalls to protect the system.
 


