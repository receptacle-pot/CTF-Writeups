## Challenge Title: SECRET KICKOFF 
 
### Flag: HQ11{d0f5293a0fef6f4af277b4bf65c72643} 
  
1. I opened the challenge and found the login and registration pages. After registering and logging in, the dashboard provided a mailbox artifact containing a hidden location. 
2. export TARGET="http://challenge.tcshackquest.com:39665" 
3. I created an account and logged in using the following commands: 
4. USER="cipher_$(date +%s)" 
5. PASS='AlphabetProbe2026!' 
6. curl -sS -i -c cookies.txt -b cookies.txt -X POST "$TARGET/register" --data-urlencode ="username=$USER" --data-urlencode "password=$PASS" --data-urlencode "confirm_password=$PASS" 
7. curl -sS -i -c cookies.txt -b cookies.txt -X POST "$TARGET/login" --data-urlencode "username=$USER" --data-urlencode "password=$PASS" 
8. I checked the dashboard to confirm successful login: 
curl -sS -L -b cookies.txt "$TARGET/" -o dashboard.html 
9. I downloaded the mailbox file and inspected its contents: 
curl -fSs -b cookies.txt "$TARGET/download" -o secret-kickoff.mbox 
10. cat secret-kickoff.mbox 
11. The last email contained decimal values and the sender signature -A, which indicated a Caesar shift of 1. 
12. The decimal values represented alphabet positions. I converted them using round(value * 26) - 1, then applied a backward Caesar shift of 1. 
13. python3 - <<'PY' 
14. values = [.769,.346,.077,.192,.615,.923,1.000,.615, 
15.           .731,.077,.577,.308,.231,.115,.615,.731, 
16.           .231,.077,.500,.115,.500,.846,.269,.269] 
17.  
18. import string 
19.  
20. cipher = ''.join(string.ascii_uppercase[round(x * 26) - 1] for x in values) 
21. decoded = ''.join(string.ascii_uppercase[(ord(c) - 65 - 1) % 26] for c in cipher) 
22.  
23. print("Ciphertext:", cipher) 
24. print("Location:", decoded) 
25. PY 
26. Decoded location: SHADOWYORANGEBOREALBLUFF 
27. Submit the Answer 
28. I submitted the recovered location using the authenticated session: 
29. curl -sS -i -b cookies.txt -c cookies.txt -X POST "$TARGET/submit" --data-urlencode "location=SHADOWYORANGEBOREALBLUFF" 
30. Then I checked the dashboard for the result: 
31. curl -sS -b cookies.txt "$TARGET/" -o result.html 
32. grep -inE 'correct|incorrect|success|flag|solved|congratulations|error' result.html 
33. sed -n '125,190p' result.html 
34. The server confirmed that the answer was correct and unlocked the flag. 
35. Flag : HQ11{d0f5293a0fef6f4af277b4bf65c72643} 
