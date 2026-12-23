Challenge Title: INK DOESN’T LIE 
 
Flag:  HQ11{a6059966b3ad4179b460f9fd69f8e4ba} 
 

1. First, I extracted the ZIP archive and checked the cache dump. 
2. unzip DT20268654224_Ink_Does_not_Lie-dF82bF9CA2.zip -d ./challenge 
3. head -n 10 ./challenge/cache_export_dF82bF9CA2.txt 
4. Inspect the Keyring 
5. I searched for the keyring entries to understand how the cache was encrypted. 
6. grep -A 1 "keyring" ./challenge/cache_export_dF82bF9CA2.txt 
7. I found that the encryption used repeating-key XOR, and the key started with 6718e8. 
8. Recover the XOR Key 
9. I used Python to test possible XOR key bytes against the JWT character set across all session records. 
10. I saved the recovery script as find_key.py and executed: 
11. python3 find_key.py 
12. It revealed a unique 26-byte XOR key: 
6718e815bd652d3f781c2e7a4106f0653015e91afa016ad3b991 
13. Decrypt and Verify Sessions 
14. Next, I created solve.py to: 
15. Decrypt the keyring and session records. 
16. Recover the JWT signing key. 
17. Verify each JWT using HS256. 
18. Separate genuine sessions from forged sessions. 
19. Find the genuine svc-vault session. 
20. I executed the script: 
21. python3 solve.py 
22. The output showed: 
Genuine records: 41  
Forged records:  4 
23. There were four forged sessions containing fake HQ!! flags. 
24. Recover the Genuine Vault Secret 
25. After verifying the JWT signatures, I found the genuine vault session: 
26. session:f81d61e2 
27. Its payload contained the actual secret. 
28. Final Flag : HQ11{a6059966b3ad4179b460f9fd69f8e4ba} 
