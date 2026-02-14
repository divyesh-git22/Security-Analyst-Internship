# Network Security Assessment Report

## 1. Objective
Perform a security assessment of a local network using Nmap and Wireshark.

## 2. Tools Used
- Nmap
- Wireshark

## 3. Target
localhost (127.0.0.1)

## 4. Scan Results

### Open Ports Identified
- 80/tcp – HTTP (Apache 2.4.58)
- 22/tcp – SSH (if open)

### Service Version Disclosure
The Apache version was visible, which may allow attackers to identify known vulnerabilities.

## 5. Traffic Analysis

Using Wireshark, TCP packets were observed during the Nmap scan.
This confirms that port scanning generates detectable network traffic.

## 6. Identified Risks

- Open ports increase attack surface
- Version disclosure may assist attackers
- Unsecured services may be exploited

## 7. Recommendations

- Close unused ports
- Implement firewall rules
- Disable version disclosure
- Monitor traffic for suspicious scans
