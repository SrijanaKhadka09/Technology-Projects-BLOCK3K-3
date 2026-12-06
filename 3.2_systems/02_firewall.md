# Basic Firewall Configuration

## Task 1 --- Install the Firewall

Run:

    sudo apt install ufw

### Screenshot



<img width="2048" height="1152" alt="image" src="https://github.com/user-attachments/assets/d3790ccc-ce61-4cd5-bb17-ecfe7e621bcc" />


## Task 2 --- Enable the Firewall

Run:

    sudo ufw enable

### Screenshot

<img width="2048" height="418" alt="image" src="https://github.com/user-attachments/assets/a7b592a8-a9ad-409d-86fc-b0b4d0445de4" />


### Questions

1.  What message appears after enabling the firewall?

    The message displayed after running sudo ufw enable is Firewall is active and enabled on system startup. This means the firewall has been successfully enabled and will automatically start when the system boots.

    

2.  Why are firewalls important?

    Firewalls are important because they protect computers and networks from unauthorised access. They monitor and control incoming and outgoing network traffic, helping block suspicious connections and protect sensitive information.
    

## Task 3 --- Allow SSH Access

Run:

    sudo ufw allow ssh
    sudo ufw status

### Screenshot

<img width="1152" height="2048" alt="image" src="https://github.com/user-attachments/assets/4543d407-e7fa-4d1f-baff-22bbe672ed9e" />


<img width="947" height="2048" alt="image" src="https://github.com/user-attachments/assets/06c333fe-1d40-4d46-81e0-28ca2ed78fda" />



### Questions

1.  What rule was added?

    The firewall rule was added to allow SSH(Secure Shell) connections, which enables remote access to the system.

    
2.  Why must SSH be allowed?

    SSH must be allowed because it provides a secure way to remotely access and manage a computer or server. It allows administrators to connect and perform tasks from another device.

    

### Reflection

Explain how firewalls help protect systems from unauthorised access.

Firewalls help protect systems by monitoring and controlling incoming and outgoing network traffic. They block unauthorised connections while allowing trusted connections. Allowing only necessary services, such as SSH, helps reduce security risks and protect sensitive information.
