# project01-nmap-scanner
# Objective
Scan a local network to discover active hosts and identify any open,closed and filtered ports

#Tools Used
Kali Linux
Nmap 7.94

## Command runs
# Discovering devices on the nettwork:
nmap -sn 192.168.100.14/24
#Results
-Found 3 active hosts: 192.168.100.1,192.168.100.5,192.168.100.14
Used nmap -sV for one specific host
192.168.100.1

#Open ports found
PORT   STATE   SERVICE
21/tcp Filtered  ftp
22/tcp Filtered  ssh
23/tcp Filterd   telnet

#What i learned
-How various nmap commands run eg,-sn,ip a and sV 
-Filtered on ports means that something(probably a firewall) is blocking pr ognoring the request completely.
-Closed ports respond but they don't have any service running.
- Nmap cam resolve hostnames revealing Isp infrastructure.

# Faith Mugera| ISC2 CERTIFIED IN CYBERSECURITY(CC)
Github:Faith Mugera



