Reconnaissance: Tools Pt.1
--------------------------

- Tools

-   NMAP
    -   Host scanning
        -   Scans hosts for open ports/services
            -   DEMO: `sudo nmap -n -p- localhost`
        -   Can check open services for vulnerabilities
            -   NMAP Scripting Engine (NSE)
            -   DEMO: `sudo nmap -A -p- localhost`
                -   `sudo nmap --script`
    -   Network mapping
        -   Looks for live hosts on a given network
        -   Can exclude hosts from scan
            -   DEMO: `sudo nmap -sn 192.168.55.0/24`
-   NETSTAT
    -   Shows network connections
    -   TCP and UDP
    -   Established connections are most interesting
    -   Great for tracking down malware connections you may not be aware of
    -   DEMO: `netstat -a`

Reconnaissance: Tools Pt.2
--------------------------

-   Packet analyzer
    -   Wireshark
    -   TCPDUMP
    -   Can grab any interesting clear-text information
        -   Telnet/FTP traffic
    -   Sometimes you see apps/services looking for a connection
        -   Kind of a "reverse" connection
    -   `tcpdump -i eth1 -XX tcp port 23 -s 0 -w test.pcap`
    -   Demo wireshark reading *topsecret.txt* on Metasploitable