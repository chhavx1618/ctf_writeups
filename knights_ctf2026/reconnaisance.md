# KnightCTF 2026


## Objective

Fine the total number of open ports given a large capture (pcapng file). Flag Format - KCTF{number}

## Approach

#### Identifying the source
Manually inspecting the capture to find the IP most requests arised from. Upon inspection, one IP was sweeping through every port (starting from 1). It was very clear that this was the Attacker IP.

#### Filtering the Packets
Collecting only the responses from the machines. This shows all the responses sent from our machine to the Attacker's IP.

#### Filtering the correct acknowlegements
Filtering the only packets which responded with a SYN-ACK. This represents the open ports. (SYN -> RST would show closed ports, whereas no response upon sending SYN would be the filtered ports)

#### Counting the ports
At this point, only a few results were left. Most of them were duplicates or some other noises left around. 

Manually checking, only [redacted] number of ports was found to be open through the above steps.

And that was the correct answer!



## Original Problem - Networking - Reconnaissance

Description - Scenario: A mid-sized e-learn company "Knight Blog" recently detected suspicious network activity on their infrastructure. As the lead forensic analyst for the Knight Security Response Team, you've been called in to investigate. The IT team has provided you with three packet captures taken at different stages of what appears to be a coordinated cyber attack. Your mission is to analyze these captures, trace the attacker's footsteps, and uncover the full scope of the breach.

Question: Our IDS flagged some suspicious scanning activity in the first capture. The attacker was probing our network to identify potential entry points. Analyze the traffic and determine how many ports were found to be open on the target system.

Download: pcap1.pcapng
