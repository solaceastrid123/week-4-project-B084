# week-4-project-B084

Mediroza Hospital – Authorized Penetration Test Report
Project: NetworkWalks – Week 4

Engagement Type: Authorized Web Application Penetration Test

Target: Mediroza Hospital (South Africa)

Domain: https://www.medirozahospital.com/

Tester: KOMBONYUN CHRISTIANA LOMMAH

Classification: Confidential – Authorized Testing Only

AUTHORIZATION NOTICE

This engagement was conducted with explicit written permission from the client. All testing was performed in a controlled environment. No real patient data was permanently stored or disclosed. This report is intended for educational and portfolio purposes only.

1. Executive Summary
 
This report documents a full penetration test performed against the Mediroza Hospital web application. The assessment followed the standard ethical hacking methodology:
•	Footprinting / Reconnaissance
•	Scanning
•	Gaining Access
•	Maintaining Access
•	Documentation & Reporting
Key Findings

   | Key Findings |                                                                       |          |
|--------------|-----------------------------------------------------------------------|----------|
|              | Finding                                                               | Severity |
| 1            | Sensitive directories exposed via robots.txt (/old, /patient, /staff) | High     |
| 2            | Weak single-factor authentication on Patient Portal                   | High     |
| 3            | SQL Injection vulnerability in login form                             | Critical |
| 4            | Weak password-protected PDF medical reports (dictionary-attackable)   | High     |
| 5            | Username enumeration via different error messages                     | Medium   |

Overall Risk Rating: HIGH – Multiple critical and high-severity issues allow unauthorized access to patient data and internal information.

2. Scope & Methodology
   
Target Scope
•	Domain: https://www.medirozahospital.com/
•	Features tested:
•	Home
•	Staff Login
•	Patient Portal
•	About / Contacts / Doctors
Tools Used

Tool	Purpose

| Tools Used                        |                                                           |
|-----------------------------------|-----------------------------------------------------------|
| Tool                              | Purpose                                                   |
| Kali Linux / Windows              | Primary testing environments                              |
| WhatWeb                           | Web technology fingerprinting                             |
| dnsrecon                          | DNS record enumeration                                    |
| whois                             | Domain registration details                               |
| curl                              | HTTP header & robots.txt inspection                       |
| wafw00f                           | WAF detection                                             |
| nslookup                          | DNS resolution                                            |
| Burp Suite                        | Request interception, SQL injection & brute-force testing |
| ExifTool                          | Metadata analysis                                         |
| NetworkWalks Hash Calculator      | PDF hash extraction                                       |
| NetworkWalks Password Cracker     | Offline password cracking                                 |
| John the Ripper wordlist          | Dictionary attacks                                        |
| Toolkit (PDF Encryption Analyzer) | PDF encryption strength analysis                          |


3. Detailed Findings
   
3.1 Reconnaissance – Sensitive Path Disclosure
   
Command used:
curl https://www.medirozahospital.com/robots.txt
Result:
The robots.txt file revealed restricted directories that the administrators did not intend to be publicly discoverable:
•	/old
•	/patient
•	/staff
Accessing /old exposed employee salary information and shareholder data in a database-like format.
Impact: Information disclosure of sensitive internal data.

3.2 Authentication Weaknesses
•	Patient Portal login used only a single factor (username + password).
•	Error messages allowed username enumeration:
o	Wrong credentials → "Username not found"
o	Valid username (admin) + wrong password → "Invalid Username"

3.3 SQL Injection – Patient Portal Login
Using Burp Suite to intercept the login request, it was confirmed that the authentication module was vulnerable to SQL Injection.
Payload that succeeded:
admin'--
This allowed successful authentication and access to patient reports, which were then downloaded.
Impact: Complete bypass of authentication → unauthorized access to medical records.

3.4 Weak Password-Protected PDF Reports
Downloaded patient reports were encrypted with weak passwords.
Process:
1.	Analyzed encryption strength with Toolkit (PDF Encryption Analyzer).
2.	Extracted hashes using NetworkWalks Hash Calculator (hash4.txt, hash5.txt, hash6.txt).
3.	Cracked passwords offline with NetworkWalks Password Cracker + John the Ripper wordlist.
Two PDFs were cracked quickly; the third required a second attempt with an expanded wordlist.
Impact: Confidential medical reports can be decrypted with common dictionary attacks.

4. Limitations Encountered
 1.	One PDF required a second cracking attempt with a larger wordlist.
 2.	Brute-force attacks were time-consuming and less effective than dictionary attacks.
 3.	Uploading a wordlist for brute-force testing was initially confusing.
 4.	PDF analysis tools on Kali Linux were less convenient, so files were transferred to a Windows environment for Toolkit analysis.
<br>
5. Recommendations
   
 1.	Immediately remediate the SQL Injection vulnerability (use parameterized queries / prepared statements).
 
 2.	Implement proper account lockout and rate limiting.
 
 3.	Return generic error messages to prevent username enumeration.
 
 4.	Enforce strong password policies and multi-factor authentication (MFA).
 
 5.	Remove or properly protect sensitive directories (/old, etc.).
 
 6.	Use strong encryption and unique, complex passwords for any sensitive documents.
 
 7.	Conduct regular security assessments and code reviews.
    <br>
   6. EVIDENCE
   	
<img width="1589" height="1024" alt="Screenshot (294)" src="https://github.com/user-attachments/assets/89cca325-afb4-42ed-a761-7fb4db358ff6" />
<img width="1441" height="1052" alt="Screenshot (292)" src="https://github.com/user-attachments/assets/35cda61c-e450-4cee-8cd7-529362000ec9" />
<img width="1631" height="959" alt="Screenshot (273)" src="https://github.com/user-attachments/assets/4998696e-1cf5-43df-917d-17ccca8e2c11" />
<img width="1920" height="1080" alt="Screenshot (277)" src="https://github.com/user-attachments/assets/c0369df5-b6fb-4a05-a39b-32239bd082b2" />
<img width="1761" height="1056" alt="Screenshot (268)" src="https://github.com/user-attachments/assets/96d4e9cd-abda-4e56-b187-c3232a5881f0" />
<img width="1553" height="1080" alt="Screenshot (293)" src="https://github.com/user-attachments/assets/6045f004-080e-4b13-8fbf-77a54f7611fb" />
<img width="1811" height="1028" alt="Screenshot (266)" src="https://github.com/user-attachments/assets/0dd62837-b843-4d5f-a1e5-19b072155ba7" />
<img width="1920" height="995" alt="Screenshot (263)" src="https://github.com/user-attachments/assets/14c79024-d9ad-4780-a87e-014767529f90" />
<img width="1863" height="1045" alt="Screenshot (261)" src="https://github.com/user-attachments/assets/a1816025-95d6-462c-9416-b2f8adfcff55" />
<img width="1809" height="1035" alt="Screenshot (260)" src="https://github.com/user-attachments/assets/067ca412-3fb6-4413-a496-6532e47df19f" />
<img width="1781" height="1024" alt="Screenshot (259)" src="https://github.com/user-attachments/assets/7a325aaa-c7a6-4dee-aa2c-95acb9146678" />
<img width="1869" height="1029" alt="Screenshot (258) (1)" src="https://github.com/user-attachments/assets/d548e080-ec3b-4b33-93e0-71264240a772" />
<img width="1920" height="1023" alt="Screenshot (258)" src="https://github.com/user-attachments/assets/1e4c732f-b25f-458e-b969-85ce64998f33" />
<img width="1920" height="1038" alt="Screenshot (256)" src="https://github.com/user-attachments/assets/f2cc5fb9-d4ec-4fc3-860c-858c507d280d" />
<img width="1920" height="1080" alt="Screenshot (253) (1)" src="https://github.com/user-attachments/assets/9621b15d-90e0-41fc-bc1a-6bed92d99564" />
<img width="1920" height="1015" alt="Screenshot (253)" src="https://github.com/user-attachments/assets/cc0fea75-6394-4b33-8bc5-5f9420ca8332" />
<img width="1920" height="1080" alt="Screenshot (246) (1)" src="https://github.com/user-attachments/assets/bf3be1cb-c1dc-40cd-b2b0-54ba5e638049" />

7. CONCLUSION
   The Mediroza Hospital web application contained multiple high- and critical-severity vulnerabilities that could allow an attacker to gain unauthorized access to patient medical records and internal organizational data.

All findings were responsibly documented under authorized testing conditions.

Disclaimer
This report is for educational and portfolio demonstration purposes only. The tester confirms that all activities were performed with explicit permission and that no real patient data was retained or disclosed.

 Author

KOMBONYUN CHRISTIANA LOMMAH 
-📌 Project Information
-Program Name: Cybersecurity at Networkwalks | Week: 04 | Project: Pentesting And Report | Repository: GitHub



