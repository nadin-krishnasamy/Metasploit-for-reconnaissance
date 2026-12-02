# Metasploit-for-reconnaissance
# Metasploit
Metasploit for reconnaissance in pentesting

# AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

Find out the ip address of the attackers system
## OUTPUT:
<img width="708" height="345" alt="image" src="https://github.com/user-attachments/assets/c153f5b4-4204-49b7-bd77-ccf08e2344ba" />


Invoke msfconsole:
## OUTPUT:
<img width="830" height="445" alt="image" src="https://github.com/user-attachments/assets/ae8f2398-2088-40c2-8778-c39a63290a64" />


Type help or a question mark "?" to see the list of all available commands you can use inside msfconsole.
<img width="1006" height="700" alt="image" src="https://github.com/user-attachments/assets/669de2c1-0bde-4f28-83ba-8996d2ecbe03" />




Port Scanning:
Following command is executed for scanning the systems on our local area network with a TCP scan (-sT) looking for open ports between 1 and 1000 (-p1-1000).
msf >  nmap -sT 192.168.1810/24 -p1-1000  (Replace with appropriate IP Address)
## OUTPUT:
<img width="757" height="340" alt="image" src="https://github.com/user-attachments/assets/565f9f97-6e13-4610-b6c8-64d74915489f" />

step4:
use the db-nmap command to scan and save the results into Metasploit's postgresql attached database. In that way, you can use those results in the exploitation stage later.

scan the targets with the command db_nmap as follows.
msf > db_nmap 192.168.181.0/24
## OUTPUT:
<img width="781" height="486" alt="Screenshot 2026-12-02 090224" src="https://github.com/user-attachments/assets/cd3c5c04-d073-48a3-b7bc-238c658d2176" />



Metasploit has a multitude of scanning modules built in. If we open another terminal, we can navigate to Metasploit's auxiliary modules and list all the scanner modules.
cd /usr/share /metasploit-framework/modules/auxiliary
kali > ls -l
## OUTPUT:
<img width="1008" height="702" alt="image" src="https://github.com/user-attachments/assets/45a9fa77-0989-4a1b-8048-dcd1350e5f8e" />



Search is a powerful command in Metasploit that you can use to find what you want to locate. 
msf >search name:Microsoft type:exploit
## OUTPUT:
<img width="1191" height="666" alt="image" src="https://github.com/user-attachments/assets/edd5b43a-a04f-4a7c-b3ec-89d29632dcbe" />



The info command provides information regarding a module or platform,

Before beginning, set up the Metasploit database by starting the PostgreSQL server and initialize msfconsole database as follows:
systemctl start postgresql
msfdb init
## OUTPUT:
<img width="808" height="127" alt="image" src="https://github.com/user-attachments/assets/771e87cf-ca09-4198-8b92-c58ee8266a99" />




## MYSQL ENUMERATION
Find the IP address of the Metasploitable machine first. Then, use the db_nmap command in msfconsole with Nmap flags to scan the MySQL database at 3306 port.
db_nmap -sV -sC -p 3306 <metasploitable_ip_address>

## OUTPUT:
<img width="1190" height="262" alt="image" src="https://github.com/user-attachments/assets/30abe73d-4cba-49e4-94f3-86172e2a6ae5" />

Use the search option to look for an auxiliary module to scan and enumerate the MySQL database.
search type:auxiliary mysql
## OUTPUT:
<img width="1190" height="477" alt="image" src="https://github.com/user-attachments/assets/a10f434d-0e76-4ae8-94c9-f65251e195ae" />


use the auxiliary/scanner/mysql/mysql_version module by typing the module name or associated number to scan MySQL version details.
use 11
Or:
use auxiliary/scanner/mysql/mysql_version
## OUTPUT:

<img width="1192" height="348" alt="Screenshot 2026-12-02 092337" src="https://github.com/user-attachments/assets/6d0a31a0-1df6-4c2f-84fb-a06c498df904" />



Use the set rhosts command to set the parameter and run the module, as follows:
## OUTPUT:

<img width="1188" height="452" alt="image" src="https://github.com/user-attachments/assets/a914439a-bc34-423d-b3ad-3712f99305bb" />


After scanning, you can also brute force MySQL root account via Metasploit's auxiliary(scanner/mysql/mysql_login) module.
## OUTPUT:
<img width="1192" height="530" alt="image" src="https://github.com/user-attachments/assets/e7dbb4e9-e37c-497e-81bd-22c56113a920" />
<img width="1192" height="111" alt="image" src="https://github.com/user-attachments/assets/37dc56f5-85a4-472a-99d0-bba39cf6dee9" />




set the PASS_FILE parameter to the wordlist path available inside /usr/share/wordlists:
set PASS_FILE /usr/share/wordlistss/rockyou.txt
Then, specify the IP address of the target machine with the RHOSTS command.
set RHOSTS <metasploitable-ip-address>
Set BLANK_PASSWORDS to true in case there is no password set for the root account.
set BLANK_PASSWORDS true
## OUTPUT:

<img width="805" height="165" alt="image" src="https://github.com/user-attachments/assets/9c8422fe-2c14-4073-9536-0e9f3ee8d778" />





## RESULT:
The Metasploit framework for reconnaissance is  examined successfully
