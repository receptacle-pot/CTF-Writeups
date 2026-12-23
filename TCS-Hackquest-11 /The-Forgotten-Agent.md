## Challenge Title: THE FORGOTTEN AGENT 
 
### Flag: HQ11{46537:AG-03:TB-2:MSK-2024-PROD-240fc2d9}  
 

1. Initial Endpoint Investigation 
2. First, I inspected the available evidence files to understand the attack. 
3. ls -lah 
4. find . -type f 
5. I searched the DNS logs for suspicious domains: 
6. grep -inE 'msyncp|update|185.220.101.47' dns_queries.log 
7. The logs showed that Maya Chen's workstation (DEVWS-0142) resolved: 
8. update.msyncp.pw 
9. 185.220.101.47 
10. Next, I checked browser download records: 
11. grep -inE 'msupdate_check|msyncp|devtechblog' browser_downloads.json squid_proxy.log 
12. This revealed a suspicious download named msupdate_check.msi. 
13. Tracing the Malicious Process 
14. I inspected the process event logs to identify how the malware was executed. 
15. grep -inE 'powershell.exe|msupdate_check.exe|certutil.exe' process_events.jsonl 
16. The investigation revealed that Chrome launched a hidden PowerShell process with PID 46537. 
17. The PowerShell process downloaded and executed the suspicious MSI file, which later launched msupdate_check.exe. 
18. I also checked network activity: 
19. grep -inE 'DEVWS-0142|update.msyncp.pw|collect' netflow_summary.json 
20. The logs showed that certutil.exe was used to send approximately 102 KB of host data to the attacker's server. 
21. Finding the Leaked Credentials 
22. Next, I investigated Maya's local environment configuration. 
23. I searched the available evidence for legacy gateway credentials: 
24. grep -RinE 'LEGACY_GW_ENDPOINT|LEGACY_GW_TOKEN' . 
25. I discovered the following configuration: 
26. LEGACY_GW_ENDPOINT=http://ai-gw-legacy.corp.internal:8080/api/v1 
27. LEGACY_GW_TOKEN=gw-tok-7a9f2c84d13e 
28. These credentials provided access to the organization's legacy AI gateway. 
29. Investigating the Legacy AI Agent 
30. I examined the deployment and trust-boundary information to identify the vulnerable agent. 
31. I searched for AG-03: 
32. grep -Rin 'AG-03' . 
33. The investigation revealed that: 
34. AG-03 was named retrieval-assistant-v1. 
35. It was running on MODEL-07. 
36. It used the claude-2.1 model. 
37. It was accessible through the legacy gateway. 
38. It shared the svc-tool-worker-shared execution identity with AG-05. 
39. It inherited restricted TB-2 Vault privileges. 
40. Unlike the other agents, AG-03 did not have a deployment manifest. 
41. 6. Tracing the Attacker's Gateway Access 
42. I searched the gateway and token audit logs: 
43. grep -inE 'AG-03|185.220.101.47|7f2ac2d93d4e5f6a' gateway_access.log token_audit.jsonl 
44. The logs showed that the external attacker IP authenticated using the leaked legacy gateway token.  
45. The attacker then submitted: 
46. POST /api/v1/agents/AG-03/run 
47. This triggered the execution: 
48. run-7f2a 
49. I checked the agent execution history and model gateway traces: 
50. grep -inE 'run-7f2a|AG-03' agent_run_history.jsonl model_gateway_traces.jsonl 
51. This confirmed that the attacker had successfully triggered the legacy AI agent. 
52. Investigating the Vault Access 
53. Next, I examined the tool-call records to understand which internal resources were accessed. 
54. grep -inE 'tc-0attack01|tc-0attack02|secret_fetch|svc-tool-worker-shared' tool_call_records.jsonl 
55. The records revealed that AG-03 invoked the secret_fetch tool using the shared service identity. 
56. The attacker accessed the TB-2 trust boundary and queried: 
57. secret/prod/infra/model-signing-key 
58. Another request targeted: 
59. secret/prod/deploy/registry-push-creds 
60. Finally, I inspected the Vault audit log: 
61. grep -inE 'req-7f2ac2d9|model-signing-key|policy-tb2-secrets' vault_audit.log 
62. The Vault response confirmed that the production model-signing secret had been retrieved. 
63. The recovered value was: 
64. MSK-2024-PROD-240fc2d9 
65. Reconstructing the Attack Chain 
66. After correlating the evidence from all the logs, I reconstructed the complete attack: 
67. Maya's workstation was compromised through a malicious MSI download. 
68. Hidden PowerShell executed the downloaded payload. 
69. The malware collected host information and exposed legacy gateway credentials. 
70. The attacker used the leaked credentials to access the legacy AI gateway. 
71. The attacker triggered the undocumented AG-03 agent. 
72. AG-03 used its shared service identity to access Vault through TB-2. 
73. The attacker retrieved the production model-signing key. 
74. Final Flag : HQ11{46537:AG-03:TB-2:MSK-2024-PROD-240fc2d9}
