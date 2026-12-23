## Challenge Title: Click Bait 

### Flag: HQ11{cf6429be1bec79d70ca2d2a65c821456} 

1. Extracting the Challenge Files 
2. First, I listed the contents of the downloaded archive. 
3. unzip -l DT20268654224_Click_Bait-A6a3A9EaE9.zip 
4. The archive contained another ZIP file. 
5. I extracted it: 
6. unzip DT20268654224_Click_Bait-A6a3A9EaE9.zip 
7. Then I listed the contents of the nested archive: 
8. unzip -l click_bait_A6a3A9EaE9.zip 
9. I extracted the nested archive: 
10. unzip click_bait_A6a3A9EaE9.zip 
11. I opened the HTML file: 
12. cat index.html 
13. Next, I inspected the downloaded PowerShell script: 
14. cat Verification_Tool.ps1 
15. I found two important variables: 
16. $encData = "Y0oPFwEbNRdbXxQGF0VFSHVbEgoSXxEcFBo1GhdCAAgUbgMRDVAMBlVMDwwKFEVIZ0wHFxFFRUcFCFZGRHUKCERUAxcBFEVIZF0UAAFYESZbVRYPAUIARQUIVmk3QgQXQBU1DwFTFUUZawMAC1gBFhQKbGlHFjMARlEACgdXEQxbVkYAC1sVCVFMA01EbwoQRhgADwVRX28+cDdSVU0GAwIMVFoGU1QHUVtRWgABVQZVCgJRBQBQBgwKV1dRABhv" 
17. $s6f = "NDhmYw==" 
18. I noticed that the PowerShell script fetched a CSS file from the attacker's server and searched for a custom header-like value: x-content-hash 
19. Since the original server was unavailable, I checked the local style.css file. 
20. cat style.css 
21. At the top, I found: /* x-content-hash: ZDZlZQ== */ 
22. First value: echo "NDhmYw==" | base64 -d 
23. Output: 48fc 
24. Second value: echo "ZDZlZQ==" | base64 -d 
25. output: d6ee 
26. The two decoded values were combined to create the XOR key: 48fcd6ee 
27. python3 -c 'import base64;d=base64.b64decode("Y0oPFwEbNRdbXxQGF0VFSHVbEgoSXxEcFBo1GhdCAAgUbgMRDVAMBlVMDwwKFEVIZ0wHFxFFRUcFCFZGRHUKCERUAxcBFEVIZF0UAAFYESZbVRYPAUIARQUIVmk3QgQXQBU1DwFTFUUZawMAC1gBFhQKbGlHFjMARlEACgdXEQxbVkYAC1sVCVFMA01EbwoQRhgADwVRX28+cDdSVU0GAwIMVFoGU1QHUVtRWgABVQZVCgJRBQBQBgwKV1dRABhv");k=bytes.fromhex("48fcd6ee");print(bytes(x^k[i%len(k)] for i,x in enumerate(d)).decode())' 
28. Verification complete. Your flag: HQ11{cf6429be1bec79d70ca2d2a65c821456} 
