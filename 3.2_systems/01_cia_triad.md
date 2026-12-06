# Exploring the CIA Triad

## Objective

Understand the **Confidentiality, Integrity and Availability (CIA)** principles using practical tasks on a Raspberry Pi.

---

# Part 1 – Confidentiality

1. Create a confidential file.

    ```bash
    nano secrets.txt
    ```

1. Write some confidential information.

1. Save the file.

1. Now restrict access:
    ```bash
    chmod 600 secrets.txt
    ```
1. Check permissions:
    ```bash
    ls -l secrets.txt
    ```

**Questions**
- Who can read this file?

- Only the file owner(user) can read and write the file. Other users cannot read, write, or execute it because the permission 600 restricts access.


- How does file permission protect confidentiality?

- File permissions protect confidentiality by preventing unauthorised users from accessing sensitive information. The chmod 600 command allows only the owner to read and modify the file, keeping confidential information private and secure.

  

## Part 2 – Integrity

1. Create a hash of the file.
    ```bash
    sha256sum secrets.txt
    ```
    _What does "hash" do?

   Hashing converts the contents of a file into a fixed-length string of characters called a hash value. It is used to check whether a file has been changed or modified.
   

1. Save the output.

1. Modify the file.
    ```bash
    nano secrets.txt
    ```

1. Run the hash again.


** Questions**
- Did the hash change?

- Yes, the hash changed after modifying the file, even if only a small change was made.


- Why do security systems use hashing?

- Security systems use hashing to protect passwords, verify file integrity, and detect unauthorised changes. It helps ensure that data has not been modified or tampered with.
   


# Part 3 – Availability

1. Check system uptime:
    ```bash
    uptime
    ```

1. List running processes:
    ```bash
    top
    ```



    <img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/ba8a818a-9acc-43b3-8963-19abf710ee25" />





**Questions**
- Why is system uptime important?

- System uptime shows how long a computer has been running without restarting or shutting down. It helps administrators monitor system stability, performance, and availability. It also helps identify unexpected shutdowns or system failures.


- What happens if a system is unavailable?

- If a system is unavailable, users cannot access its services, applications, or data. This can interrupt work, cause delays, lead to data loss, and affect business operations.



## Deliverables
Include:
- Screenshot of file permissions



   <img width="740" height="1600" alt="image" src="https://github.com/user-attachments/assets/c81d232f-01dc-47d1-ba40-b9bd4fb84a83" />





- Screenshot of hash results

<img width="2048" height="322" alt="WhatsApp Image 2026-12-06 at 20 21 38" src="https://github.com/user-attachments/assets/77f84b35-e0d3-411b-80f7-624475fc9676" />


  
- Answers to questions
- Reflection
    >Explain how this activity demonstrated the CIA triad.

    The CIA triad consists of three important principles of information security:

     1. Confidentiality: The file permission command restricted access to confidential information, allowing only the owner to read and modify the file.
 
     2. Integrity: SHA-256 hashing helped identify changes in the file by generating a different hash value after modification.
 
     3. Availability: The uptime and top commands helped monitor system availability, performance and running processes.
 
- Overall, this activity helped me understand how file permissions, hashing, and system monitoring contribute to protecting information and maintaining system security.
    
    
