## Challenge Title: Built Different 

### Flag: HQ11{4e791f196629d732f9c41b892cf44361} 


1. Extract the ZIP 
2. unzip challenge.zip 
3. Inspect JPEG dimensions 
4. exiftool 6e842f2aac.jpg 
5. Patch the JPEG height 
6. python3 -c 'p="6e842f2aac.jpg";b=bytearray(open(p,"rb").read());b[211:213]=(1536).to_bytes(2,"big");open("patched_1536.jpg","wb").write(b)' 
7. Open the restored image 
8. xdg-open patched_1536.jpg 
9. The hidden text at the bottom revealed the flag. 
10. Flag : HQ11{4e791f196629d732f9c41b892cf44361}
