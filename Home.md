# Welcome to the Penetration Testing CheatSheet

## GENERAL

#### * Nmap Scanning

##### Fast results with version:

nmap -sV --max-retries 1 --min-rate 5000 <IP> -p-

##### Fast results with version and run default vuln scripts:

nmap -sV -sC --max-retries 1 --min-rate 5000 <IP> -p-

#### * Directory Traversal

##### Basic
 
gobuster -u http://<IP/DOMAIN> -w /usr/share/wordlists/dirb/big.txt -t 200

##### No Certificate Check, SSL 

gobuster -u https://<IP/DOMAIN> -w /usr/share/wordlists/dirb/big.txt -t 200 -k

##### Basic

wfuzz -c -z file,/usr/share/wordlists/wfuzz/general/big.txt --hc 404,403 -u http://<IP/DOMAIN>/FUZZ

