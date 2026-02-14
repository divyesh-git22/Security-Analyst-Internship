
## Objective
Perform a basic network scan using Nmap to identify open ports and services.

## Scan Command Used
nmap localhost

## Findings

### 80/tcp – HTTP
Port 80 is open, indicating a web server (Apache) is running.

### 3306/tcp – MySQL
Port 3306 is open, indicating that a MySQL database server is running.

This port is used for database communication. If exposed to external networks, it may allow attackers to attempt unauthorized database access.


## Significance

Open ports expose services to the network. 
If not properly secured, attackers may exploit these services.

## Conclusion

Basic network scanning helps identify exposed services and potential security risks.

## Screenshot

![Nmap Scan Output](../Screenshot/Task1/task1.png)
