# Understanding File Permissions

## Task 1 --- Create a File

Run:

    touch secret.txt
    ls -l secret.txt

### Screenshot

<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 28 (2)" src="https://github.com/user-attachments/assets/bfe2f48c-6c29-4450-8820-7a31cddec525" />


### Questions

1.  Who owns the file?


  The file secret.txt is owned by the user team23. The group owner is also team23.



  
2.  What are the default permissions?


   The permission shown are -rwx------.


   This means:
 Owner(team23): Read, write and execute permissions.

Group: No permissions.

Others: No permissions 





### Reflection

Why is file ownership important in Linux systems?


File ownership is important in Linux because it controls who can access, read, write or execute a file. It helps protect private information and prevents unauthorised users from changing or deleting important files. It also helps administrators manage security and control access to files.



`

## Task 2 --- Restrict File Permissions

Run:

    chmod 600 secret.txt
    ls -l secret.txt

### Screenshot

<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 28 (5)" src="https://github.com/user-attachments/assets/98ee0e62-61bf-4838-a5ea-1e9db2d1f8d7" />


### Questions

1.  Who can read the file now?


  Only the file owner (team23) can read and write the file.




2.  Who cannot access it?



  Group members: Cannot read, write, or execute the file.


  Other users: Cannot read, write, or execute the file.




  



## Task 3 --- Open Permissions (Security Risk)

Run:

    chmod 777 secret.txt
    ls -l secret.txt

### Screenshot

<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 28 (3)" src="https://github.com/user-attachments/assets/e0bf561e-daab-4bf2-8f1e-00e4679bf322" />


### Questions

1.  Who can access the file now?

  
    Everyone can access the file, including the owner, group members, and other users. They all have permission to read, write, and execute it.






2.  Why might this configuration be dangerous?



    It is dangerous because anyone can read, modify, or execute the file. This can lead to unauthorized changes, data theft, or misuse of the file.
