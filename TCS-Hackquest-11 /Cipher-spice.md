## Challenge Title: CIPHER SPICE 
 
### Flag: HQ11{7b2ad9e2d8bc113a6b87bda9a786776f}  
 

1. Extract the archive 
2. unzip challenge.zip 
3. Identify the binary 
4. file cipherspice_ad45CcbBe2 
5. Disassemble the binary 
6. objdump -d -M intel cipherspice_ad45CcbBe2 | less 
7. Inspect the target bytes 
8. objdump -s -j .rodata cipherspice_ad45CcbBe2 
9. Recover the flag : python3 -c 't=bytes.fromhex("7b4989891d852f8f292399218f239b2f2d89898d29872f9b852f232979929859b878585872711");print(bytes((((b>>1)|(b<<7))&255)^245 for b in t).decode())’ 
10. Verify the flag: ./cipherspice_ad45CcbBe2 
11. Final Flag : HQ11{7b2ad9e2d8bc113a6b87bda9a786776f} 
