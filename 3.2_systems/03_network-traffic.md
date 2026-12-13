# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot



<img width="947" height="2048" alt="image" src="https://github.com/user-attachments/assets/6fa99ac8-5c1c-4bc0-b85d-2e36ef150e0c" />


## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot


<img width="947" height="2048" alt="image" src="https://github.com/user-attachments/assets/f321764f-44e1-48df-9251-c652fe9edda9" />


### Questions

1.  What types of traffic do you observe?

   I observed different types of network traffic, including TCP, UDP, and DNS traffic.These are used for communication between devices and servers.

   
2.  Can you identify IP addresses?

    Yes, I could identify source and destination IP addresses. They show which device is sending and receiving network data.

    
3.  Do you see DNS queries?

    Yes, DNS queries can be observed. They are used to translate website domain names into IP addresses.


### Reflection

Explain what network monitoring can reveal about system activity.

Network monitoring helps us understand what is happening on a system. It can show communication between devices, IP addresses, websites accessed, and different types of network traffic. It can also help detect unusual or suspicious activities.



## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?

    Yes, sensitive information such as usernames, passwords, and personal details could appear in network traffic if the communication is not properly encrypted.


    
2.  Why is HTTPS important for protecting communications?

   HTTPS encrypts communication between a browser and a website. It helps protect sensitive information from attackers and prevents others from easily reading the exchanged data.

   

### Reflection

Describe what you learned about network visibility and security.

I learned that network monitoring provides visibility into communication between devices and helps identify suspicious activities. I also learned that HTTPS is important because encryption protects sensitive information and improves network security.



