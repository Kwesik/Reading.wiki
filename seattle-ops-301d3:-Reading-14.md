# Port scanning


Network scanning is a process that identifies a list of active hosts on a network and maps them to their IP addresses, which need to be compiled before running a port scan.
The network scanning process is also known as host discovery, which is often the first step hackers take in staging an attack. They use two primary protocols: Address Resolution Protocol (ARP) scans and various ICMP scans. An ARP scan maps IP addresses to media access control (MAC) addresses and can be used to determine hosts that are active. It only works within a local-area network (LAN), so the attacker must be connected to the internal network.
Various ICMP packets can be used to conduct a network scan outside the LAN, such as address mark, echo, and timestamp requests. Discovering hosts depends on receiving a reply from targeted hosts. Not receiving a response means there is no host at the target address or the request was blocked by a firewall or packet filter.
Once the network scan has been completed and a list of available hosts compiled, a port scan attack can identify the usage of specific ports. It will typically classify ports as open, closed, or filtered.
