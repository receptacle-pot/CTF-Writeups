## Challenge Title:  Identity Leak

### Flag:  HQ11{519f2daf7830def44b8bb131edf7a9d3} 

1. Extracting the Files 
2. First, I checked the downloaded ZIP archive. 
3. unzip -l DT20268654224_Identity_Leak-dA4f2233Dd.zip 
4. I found another ZIP file inside the archive. 
5. I extracted the first archive: 
6. unzip DT20268654224_Identity_Leak-dA4f2233Dd.zip 
7. Then extracted the nested ZIP: 
8. unzip identity_leak_dA4f2233Dd.zip 
9. It contained two files: 
10. cert_dA4f2233Dd.pem 
11. key_dA4f2233Dd.pem 
12. These were an X.509 certificate and its associated private key. 
13.  Investigating the Certificate 
