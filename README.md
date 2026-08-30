## Bind Shell and Reverse Shell Using Metasploitable Framework
Hands-on cybersecurity learning project focused on Metasploit Framework, penetration testing concepts, and security testing in authorized lab environments.

---
## 📑Table Content
- Introduction
- Project Overview
- Lab Environment
- Bind Shell
      - How its Work
      - Practical SS
- Reverse Shell
      - How its Work
      - Practical SS
-Reverse Shell and Bind Shell Working
     
---
## 🛡️Introduction
Metasploitable is an intentionally vulnerable virtual machine (VM) created for cybersecurity learning and penetration-testing practice.
It is designed with many security vulnerabilities so that students and security professionals can safely practice attacks in a controlled lab environment, rather than attacking real systems.


## 📋Project Overview
Conducted a vulnerability assessment and penetration-testing lab using Kali Linux and Metasploitable, an intentionally vulnerable virtual machine. Performed reconnaissance and port scanning using Nmap, identified vulnerable services and configurations, and used Metasploit to validate selected vulnerabilities in a controlled environment. Documented the findings, security risks, and recommended remediation measures to improve system security.

---
## 💻Lab Environment
- Attacker Machine: Kali Linux
- Target Machine: Metasploitable
- Virtualization: VMware
- Tools: Netcat, Nmap, Metasploit Framework
- Purpose: Demonstrate and analyze Bind Shell and Reverse Shell communication in a controlled environment.
---

  ## 🔗Bind Shell
- A **Bind Shell** is a type of remote connection where the **target machine listens on a specific port** and waits for the attacker to connect. In this project, Kali Linux was used as the testing machine and Metasploitable was used as the target machine.
After connecting to the target, we could access the shell and view basic information about the target system. The activity was performed in an isolated lab environment for learning and security testing.

  <img width="1437" height="756" alt="image" src="https://github.com/user-attachments/assets/091fd756-fd85-456b-a8c5-d8372053afa8" />
  
  In your Metasploitable lab:
####  Kali Linux (Client/Attacker) → Connection Request → Metasploitable (Listening Port) → Shell

## ⚙️How it works
1. A shell is made **available on the target machine.**
2. The target listens for an **incoming connection on a specific port.**
3. Kali Linux **connects to that listening port.**
4. A shell session is **established.**
5. The tester can perform **authorized commands** within the lab.

### Practical SS
Bind Shell Connection: Metasploitable is configured to listen on port 4444 using Netcat. Kali Linux connects to the target's listening port, resulting in a shell connection. The screenshot shows the successful connection from 192.168.57.135 and access to the target's Bash shell.

Figure caption:
**Figure: Successful Bind Shell connection between Kali Linux and Metasploitable.**

**PRACTICAL FLOW OF BIND SHELL**
<img width="1167" height="612" alt="image" src="https://github.com/user-attachments/assets/524c60cd-14fc-4f26-8720-cbeb1393092f" />

- Demonstrated a Netcat bind shell connection in a controlled lab environment.**Connected to a listening service on port 4444**, **verified remote shell access, enumerated files using ls, identified the active user account with whoami, and gathered network information using ifconfig.** This exercise illustrates basic remote shell interaction and system enumeration techniques in a cybersecurity testing environment.
<img width="1153" height="523" alt="bindshell" src="https://github.com/user-attachments/assets/abb10f47-1a29-43ef-bf9a-cd5e6a3216d9" />

---
## 🔄Reverse Shell 
- Reverse Shell Connection: Kali Linux is configured to listen for an incoming connection on a specific port using Netcat. The Metasploitable target machine connects back to the Kali Linux machine, resulting in a reverse shell connection. The screenshot shows the successful connection from the target machine and access to its Bash shell.

Figure caption:
**Figure: Successful Reverse Shell connection between Metasploitable and Kali Linux.**

**PRACTICAL FLOW OF REVERSE SHELL**
<img width="1075" height="567" alt="image" src="https://github.com/user-attachments/assets/417956a8-b243-4000-afad-ad7f5ba7bd0b" />
configuring a listener on port 4444, a connection was successfully established. The activity highlights listener setup, connection testing, error troubleshooting, and shell interaction using Netcat.
<img width="1167" height="617" alt="reverseshell connection estab" src="https://github.com/user-attachments/assets/d844758c-1705-4308-89fa-f53161ae79ed" />

--- 
## 🔐How a Reverse Shell Works
The practical flow is:

**1: Attacker Starts a Listener**
The attacker starts a listener on their machine and waits for an incoming connection.

 **2: Target Executes the Payload**
When a vulnerable target executes a reverse-shell payload, the target attempts to establish an outbound connection.

 **3: Target Connects Back**
The target connects to the attacker's IP address and listening port.

 **4: Connection Is Established**
The attacker's listener receives the connection and establishes a shell session.

 **5: Commands Are Sent**
The attacker can send commands through the shell, and the target executes those commands.

**6: Output Is Returned**
The target sends the command output back through the established connection.

- Demonstrated a successful Netcat shell connection in a lab environment. A listener was configured on port 4444, and a remote system connected to it. Basic identification commands (hostname and whoami) were executed to verify access to the target machine. This exercise highlights listener setup, remote shell connectivity, and system identification using Netcat.
<img width="1144" height="520" alt="reverseshell" src="https://github.com/user-attachments/assets/01ae1d73-58b3-411e-b99a-78dbde189894" />

 



                                Bind Shell and Reverse Shell Working
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/d06408f3-6e4d-424f-95e2-3fdab9003615" />


## ⚠️Desclaimer

This practical is intended strictly for educational and authorized cybersecurity training purposes. Reverse-shell techniques should only be performed in a controlled laboratory environment, such as Kali Linux, Metasploitable, or other systems that you own or have explicit permission to test. Do not use these techniques to gain unauthorized access to computers, networks, accounts, or systems. Any misuse of the information provided is the sole responsibility of the individual performing the activity.





