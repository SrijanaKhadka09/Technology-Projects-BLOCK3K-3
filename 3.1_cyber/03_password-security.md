# Password Security

## Task 1 --- Test a Weak Password

Run:

    echo "password123" | cracklib-check

### Screenshot



<img width="2048" height="1536" alt="WhatsApp Image 2026-11-23 at 23 21 28 (6)" src="https://github.com/user-attachments/assets/680a82df-9d6f-486c-b8ed-0a3917f4d364" />





### Questions

1.  What does the tool say about the password? 


    The tool says that "password123" is based on a dictionary word, meaning it is a commonly used and easily guessable password.


    
2.  Why is this password weak?


    This password is weak because it uses a common word followed by simple numbers. Hackers can easily guess or crack it using dictionary attacks.



    
### Reflection

Explain why weak passwords are dangerous.


  Weak passwords are dangerous because hackers can easily guess or crack them, allowing unauthorized access to personal accounts and sensitive information. This can lead to identity theft, data loss, financial fraud, and privacy breaches.





## Task 2 --- Test a Strong Password

Run:

    echo "Tr4!nBicyclePlanet" | cracklib-check

### Screenshot

  <img width="1536" height="1159" alt="WhatsApp Image 2026-11-23 at 23 21 29 (1)" src="https://github.com/user-attachments/assets/f782c360-30b5-4a71-a657-a803e713984a" />


### Questions

1.  What result did the tool return?


   The tool returned "OK", which means the password passed the password-strength check.


   
2.  What characteristics make this password stronger?


    It contains a combination of uppercase and lowercase letters.



    It includes numbers and special characters.



    It is longer than a simple password.



    It is more complex and harder to guess.


   

### Reflection

Describe at least three characteristics of strong passwords.



  Be long, preferably 12–16 characters or more.



 Include uppercase letters, lowercase letters, numbers, and special characters.



 Avoid common words, personal information, and predictable patterns.




## Task 3 --- Password Analysis

Evaluate the following passwords:

-   123456
-   qwerty
-   P@ssword1
-   correcthorsebatterystaple

### Questions

1.  Which passwords are weak?


   123456 – Very weak because it is a common number sequence.



   qwerty – Very weak because it uses a common keyboard pattern.



   P@ssword1 – Weak because it is based on the common word "password", even though it includes a symbol and a number.
















   
2.  Which password is strongest?


     correcthorsebatterystaple is the strongest because it is long and contains multiple words, making it harder to guess or crack.


















    
3.  Why?


     Long passwords with unpredictable combinations of words are generally harder to crack. Short, common words and predictable patterns make passwords easier for hackers to guess.




    

### Reflection

Explain what you learned about password strength.



 I learned that a strong password should be long, unique, and difficult to guess. Using common words, simple numbers, or keyboard patterns makes passwords weak. It is important to use different passwords for different accounts to keep personal information safe.
