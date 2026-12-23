## Challenge Title: MURPHY’S ECHOES 
 
### Flag:  Flag: HQ11{a1e4d27be42d142547e2f19904591403} 
  

1. Extract the PCAP 
2. unzip DT20268654224_Murphys_Echoes-492be3EB9c.zip 
3. Inspect UDP status messages 
4. tshark -r Murphys_Echoes_492be3EB9c.pcap -Y "udp.srcport==5000 && udp.dstport==5001" -V 
5. Look for header inspection: OFF. 
6. Identify suspicious ICMP packets 
7. tshark -r Murphys_Echoes_492be3EB9c.pcap -Y "icmp.type==8" -T fields -e frame.number -e ip.src -e ip.id -e ip.flags -e ip.frag_offset -e icmp.seq 
8. Extract hidden ASCII characters 
9. Install Scapy: 
10. pip install scapy 
11. Create the extraction script: python3 -c 'from scapy.all import *; d={}; exec("for p in rdpcap(\"Murphys_Echoes_492be3EB9c.pcap\"):\n if IP in p and ICMP in p and p[ICMP].type==8:\n  i=p[IP].id\n  if i>>8 in (76,77,78): d.setdefault(i>>8,{})[i&255]=chr(p[IP].frag&255)"); [print(chr(k), "".join(v[i] for i in sorted(v))) for k,v in sorted(d.items())]' 
12. Run the script 
13. python3 solve.py 
14. Flag: HQ11{a1e4d27be42d142547e2f19904591403}
