# Splunk Log Analysis Lab

## Objective


The Detection Lab project aimed to establish a controlled environment for simulating and analyzing security events. The primary focus was to ingest and analyze logs within a SIEM system, with a focus on identifying failed authentication attempts and suspicious login behavior.

### Skills Learned

- Log ingestion and analysis of Windows Event Logs (Security, System, Application)
- SOC-based investigation of suspicious activity (e.g., failed logins, account enumeration)
- Creating and refining searches using Splunk (SPL)
- Identifying normal vs. anomalous behavior and documenting findings

### Tools Used


- Security Information and Event Management (SIEM) system for log ingestion and analysis.


## Steps
Splunk was configured to ingest Windows Event Logs, enabling analysis of authentication 
events and system activity 
<img width="1920" height="922" alt="Screenshot 2026-03-26 190557" src="https://github.com/user-attachments/assets/707b6f39-76ed-47eb-8746-1e4c22aa0869" />
Authentication logs were filtered and analyzed using Splunk search queries to identify failed and 
successful login activity. 
<img width="1920" height="961" alt="Screenshot 2026-03-26 191642" src="https://github.com/user-attachments/assets/90fbac3b-7813-44dd-9d1f-7c4f4f088cce" />
Simulated multiple failed login attempts and identified them using Event Code 4625. 
<img width="1875" height="926" alt="Screenshot 2026-03-26 195117" src="https://github.com/user-attachments/assets/7f6755b5-81e4-4e04-a28b-90f6144e88ac" />
<img width="812" height="791" alt="Screenshot 2026-03-26 195144" src="https://github.com/user-attachments/assets/f50c5270-bd32-4b2a-8f5d-db2cfa0430b3" />

Successful login events were analyzed using Event Code 4624 to compare authentication 
behavior.
<img width="1904" height="943" alt="Screenshot 2026-03-26 195353" src="https://github.com/user-attachments/assets/0c99ee27-5e67-45e9-9a82-bee398d0d12b" />
<img width="947" height="627" alt="Screenshot 2026-03-26 195420" src="https://github.com/user-attachments/assets/e9bb6d9d-6b5a-432d-b02a-652af94093b6" />
## Mitigation Strategies
- Implement account lockout policies after multiple failed login attempts to prevent brute
force attacks.
- Monitor authentication logs for repeated failures within short time intervals 
- Configure alerts for abnormal login behavior patterns.
- Investigate repeated login failures to determine whether activity is user error or potential 
unauthorized access.
## Security Interpretation
- Repeated authentication failures are commonly viewed as potential 
indicators of unauthorized access attempts. Correlating failed and successful login events helps 
analysts determine whether activity is benign or requires further investigation.
## Conclusion
- This lab provided hands-on experience with log ingestion, filtering, and analysis using Splunk. It 
strengthened my understanding of authentication events, anomaly detection, and how SOC 
analysts investigate potential security incidents.
