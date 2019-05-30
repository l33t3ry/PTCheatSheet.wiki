Hunting 
----------------------------
finding out new attacks TTPs and malwares in underground hacking forums, darkwebs , virustotal, incident response rengagements, honeypots etc etc 

Feature Extraction ( Static )     
----------------------------
Timestamp: when binary is compiled etc etc , how long gang have been running ( info can be change by attacker )    
Digital certificates: signing the malware, self signed certificate    
Exif metadata: Author, language, Mime Type, etc    
Import Table Hash ( imphash )    
Sequence of identical bytes in the same order ( like a signature. SSDeep tool )     
Strings: C2 IP, Mutex, PDB path, Custom error message, etc etc     

Behavior Extraction ( Dynamic )     
----------------------------
Normally detected by running the sample in Sandbox,    
Dumping the sample from Memory    
Capturing Malicious Events like injecting into other processes, execute from internet, creating a file in suspicious     location, ransomware, multiple files overwrite etc etc .     
Keystrokes Interception    
Persistence in the registry etc etc     
Passive DNS, what IP point to DNS and what DNS point to IP.    





