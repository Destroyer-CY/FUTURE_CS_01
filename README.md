# Vulnerability Assessment Report

## Future Interns - Cyber Security Task 01

**Intern:** Abin Prakash

## Project Overview
This project demonstrates a read-only security assessment using Android and Termux.

## Tools Used
- Termux
- Nmap
- Curl
- OpenSSL
- Python HTTP Server
- Google Chrome

## Live Website Assessment
Target: demo.testfire.net

- Expired SSL/TLS certificate identified.
- Certificate expiry: 21 June 2026.

## Local Lab Assessment
Target: 127.0.0.1:8080

- Open TCP port 8080
- Server version disclosure
- Missing Content-Security-Policy
- Missing X-Frame-Options
- Missing X-Content-Type-Options
- Directory listing enabled

## Recommendations
- Renew expired TLS certificates.
- Configure appropriate security headers.
- Restrict unnecessary server information.
- Disable unnecessary directory listing.

## Project Report
[Vulnerability Assessment Report](Vulnerability_Assessment_Report.pdf)

## Limitations
The assessment was conducted using an Android phone.
OWASP ZAP was not used. Live website header analysis
was limited by certificate verification failure.
Local lab findings are separate from live website findings.

## Conclusion
This project provided practical experience in network
scanning, certificate verification, security header
analysis and vulnerability reporting.

#futureinterns #cybersecurity
