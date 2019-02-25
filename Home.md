# Welcome to the Penetration Testing CheatSheet

## GENERAL

#### * Nmap Scanning

##### Fast results with version:

nmap -sV --max-retries 1 --min-rate 5000 target -p-

##### Fast results with version and run default vuln scripts:

nmap -sV -sC --max-retries 1 --min-rate 5000 target -p-

#### * Directory Traversal

##### GoBuster Basic
 
gobuster -u http://target -w /usr/share/wordlists/dirb/big.txt -t 200

##### GoBuster No Certificate Check, SSL 

gobuster -u https://target -w /usr/share/wordlists/dirb/big.txt -t 200 -k

##### WFUZZ Basic

wfuzz -c -z file,/usr/share/wordlists/wfuzz/general/big.txt --hc 404,403 -u http://target/FUZZ

##### ffuf Basic 

ffuf -w /usr/share/wordlists/dirb/big.txt -u https://target/FUZZ

##### ffuf Get Fuzzing

ffuf -w /path/to/paramnames.txt -u https://target/script.php?FUZZ=test_value -fs 4242

##### ffuf Password POST request Fuzzing , ignore results that are 401 error code

ffuf -w /usr/share/wordlists/rockyou.txt -X POST -d "username=admin\&password=FUZZ" https://target/login.php -fc 401

