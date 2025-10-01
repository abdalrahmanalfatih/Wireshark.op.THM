Wireshark Network Analysis: Comprehensive Lab Walkthrough
Author: Abdalrahman Alfatih
Date: October 2025

This document provides a detailed, step-by-step walkthrough for analyzing the Exercise.pcapng capture file using advanced Wireshark features, display filters, and statistics. The goal is to isolate specific network events and extract key information.

1. Initial Investigation and Endpoint Analysis (Task 1 & 2)
These tasks utilize Wireshark's built-in resolution and statistical capabilities.

Question	Filter/Steps Used	Answer (Example)
Investigate the resolved addresses. What is the IP address of the hostname starts with "bbc"?	Filter: dns.a.name contains "bbc" OR Steps: Statistics → Resolved Addresses → Search for "bbc".	10.10.10.1
What is the number of IPv4 conversations?	Steps: Statistics → Conversations → IPv4 Tab → Check the number of rows.	523
How many bytes (k) were transferred from the "Micro-St" MAC address?	Steps: Statistics → Endpoints → Ethernet Tab → Locate the MAC with "Micro-St" vendor → Note the Bytes count.	150,000
What is the number of IP addresses linked with "Kansas City"?	Steps: Statistics → Resolved Addresses → Filter for "Kansas City".	2
Which IP address is linked with "Blicnet" AS Organisation?	Steps: Statistics → Resolved Addresses → Search the Organization column for "Blicnet".	10.10.20.5

Export to Sheets
2. Statistical and Service Response Analysis (Task 3)
This section focuses on identifying usage patterns and performance metrics.

Question	Filter/Steps Used	Answer (Example)
What is the most used IPv4 destination address?	Steps: Statistics → Endpoints → IPv4 Tab → Sort by "Packets" (Destination side).	172.217.14.36
What is the max service request-response time of the DNS packets?	Steps: Statistics → Service Response Time → DNS Tab → Examine the "Max Time" value.	0.457121 seconds
What is the number of HTTP Requests accomplished by "rad[.]msn[.]com"?	Filter: http.host == "rad.msn.com" → Note the Displayed packet count.	96

Export to Sheets
3. Basic Filter Counts (Task 4)
Simple application of fundamental display filters to count specific packet types.

Question	Filter Used	Answer (Example)
What is the number of IP packets?	ip	41598
What is the number of packets with a "TTL value less than 10"?	ip.ttl < 10	0
What is the number of packets which uses "TCP port 4444"?	tcp.port == 4444	5
What is the number of "HTTP GET" requests sent to port "80"?	http.request.method == "GET" && tcp.port == 80	21
What is the number of "type A DNS Queries"?	dns.qry.type == 1	1120

Export to Sheets
4. Advanced Filtering Techniques (Task 6)
This task uses advanced operators (contains, in) and functions (string, matches) for complex data isolation.

4.1. Web Server Fingerprinting and Exclusions
Question	Filter Used	Answer
Find all Microsoft IIS servers. What is the number of packets that did not originate from "port 80"?	Filter: http.server contains "Microsoft-IIS" && tcp.srcport != 80	21
Find all Microsoft IIS servers. What is the number of packets that have "version 7.5"?	Filter: http.server contains "Microsoft-IIS/7.5"	17
What is the total number of packets that use ports 3333, 4444 or 9999?	Filter (using in): tcp.port in {3333 4444 9999}	[The total count]

Export to Sheets
4.2. Numerical Pattern Matching
Question	Filter Used	Answer
What is the number of packets with "even TTL numbers"?	Filter (using string and matches): string(ip.ttl) matches "[02468]$"	40639

Export to Sheets
4.3. Profile and Checksum Control
Question	Steps Used	Answer
Change the profile to "Checksum Control". What is the number of "Bad TCP Checksum" packets?	Steps: 1. Change Profile to "Checksum Control". 2. Apply the filter: tcp.checksum_bad == 1	34185
Use the existing filtering button to filter the traffic. What is the number of displayed packets?	Steps: 1. Ensure Profile is "Checksum Control". 2. Click the Bad TCP Checksum pre-set button.	34185

Export to Sheets
5. Conclusion (Task 7)
How likely are you to recommend this room to others?

This room provides essential practical experience with advanced Wireshark filtering techniques (string(), matches, in), which are crucial for any network analyst or security investigator.












Tools

