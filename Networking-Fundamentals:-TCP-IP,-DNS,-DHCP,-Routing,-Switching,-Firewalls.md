# Networking Fundamentals: TCP/IP, DNS, DHCP, Routing, Switching, Firewalls

## Table of Contents
- [Introduction to Networking](#introduction-to-networking)
- [TCP/IP Protocol Suite](#tcpip-protocol-suite)
- [DNS (Domain Name System)](#dns-domain-name-system)
- [DHCP (Dynamic Host Configuration Protocol)](#dhcp-dynamic-host-configuration-protocol)
- [Routing](#routing)
- [Switching](#switching)
- [Firewalls](#firewalls)
- [Practical Labs & Examples](#practical-labs--examples)
- [Troubleshooting Guide](#troubleshooting-guide)

## Introduction to Networking

### What is Computer Networking?
Computer networking is the practice of connecting computers and other devices to share resources and communicate with each other.

**Key Concepts:**
- **Nodes**: Any connected device (computers, servers, printers, etc.)
- **Links**: Connection medium between nodes (wired or wireless)
- **Protocols**: Rules governing data transmission
- **Topology**: Physical or logical arrangement of network

### OSI Model vs TCP/IP Model

#### OSI Model (7 Layers)
```
Layer 7: Application - HTTP, FTP, SMTP
Layer 6: Presentation - Encryption, Compression
Layer 5: Session - Session management
Layer 4: Transport - TCP, UDP
Layer 3: Network - IP, ICMP
Layer 2: Data Link - Ethernet, MAC addresses
Layer 1: Physical - Cables, signals
```

#### TCP/IP Model (4 Layers)
```
Application Layer (L5-L7): HTTP, FTP, DNS
Transport Layer (L4): TCP, UDP
Internet Layer (L3): IP, ICMP
Network Access Layer (L1-L2): Ethernet, WiFi
```

## TCP/IP Protocol Suite

### IP Addressing

#### IPv4 Addressing
```bash
# IPv4 Address Format: 192.168.1.1
# Subnet Mask: 255.255.255.0
# CIDR Notation: 192.168.1.0/24

# Private IP Ranges:
# 10.0.0.0/8
# 172.16.0.0/12
# 192.168.0.0/16
```

#### IPv6 Addressing
```bash
# IPv6 Format: 2001:0db8:85a3:0000:0000:8a2e:0370:7334
# Shortened: 2001:db8:85a3::8a2e:370:7334

# Private Ranges:
# fc00::/7 - Unique Local Addresses
# fe80::/10 - Link-Local Addresses
```

### TCP (Transmission Control Protocol)

#### TCP Three-Way Handshake
```
Client → Server: SYN (Synchronize)
Server → Client: SYN-ACK (Synchronize-Acknowledge)
Client → Server: ACK (Acknowledge)
```

#### TCP Header Structure
```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Source Port          |       Destination Port        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                        Sequence Number                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Acknowledgment Number                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Data |           |U|A|P|R|S|F|                               |
| Offset| Reserved  |R|C|S|S|Y|I|            Window             |
|       |           |G|K|H|T|N|N|                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |         Urgent Pointer        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Options                    |    Padding    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             Data                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### TCP Socket Programming Example

**Python TCP Server:**
```python
import socket
import threading

class TCPServer:
    def __init__(self, host='localhost', port=8080):
        self.host = host
        self.port = port
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        self.socket.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    
    def start(self):
        self.socket.bind((self.host, self.port))
        self.socket.listen(5)
        print(f"Server listening on {self.host}:{self.port}")
        
        while True:
            client_socket, address = self.socket.accept()
            print(f"Connection from {address}")
            client_thread = threading.Thread(
                target=self.handle_client,
                args=(client_socket, address)
            )
            client_thread.start()
    
    def handle_client(self, client_socket, address):
        try:
            # Receive data from client
            data = client_socket.recv(1024)
            print(f"Received: {data.decode('utf-8')}")
            
            # Send response
            response = "HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\nHello, Client!"
            client_socket.send(response.encode('utf-8'))
        except Exception as e:
            print(f"Error handling client: {e}")
        finally:
            client_socket.close()

if __name__ == "__main__":
    server = TCPServer()
    server.start()
```

**Python TCP Client:**
```python
import socket

class TCPClient:
    def __init__(self, host='localhost', port=8080):
        self.host = host
        self.port = port
    
    def send_message(self, message):
        try:
            # Create socket and connect
            client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            client_socket.connect((self.host, self.port))
            
            # Send message
            client_socket.send(message.encode('utf-8'))
            
            # Receive response
            response = client_socket.recv(1024)
            print(f"Server response: {response.decode('utf-8')}")
            
        except Exception as e:
            print(f"Error: {e}")
        finally:
            client_socket.close()

if __name__ == "__main__":
    client = TCPClient()
    client.send_message("Hello, Server!")
```

### UDP (User Datagram Protocol)

#### UDP Header Structure
```
0      7 8     15 16    23 24    31  
+--------+--------+--------+--------+ 
|     Source      |   Destination   | 
|      Port       |      Port       | 
+--------+--------+--------+--------+ 
|                 |                 | 
|     Length      |    Checksum     | 
+--------+--------+--------+--------+ 
|                                   |
|              Data                 |
|                                   |
+-----------------------------------+
```

#### UDP Socket Programming Example

**Python UDP Server:**
```python
import socket

class UDPServer:
    def __init__(self, host='localhost', port=8080):
        self.host = host
        self.port = port
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    
    def start(self):
        self.socket.bind((self.host, self.port))
        print(f"UDP Server listening on {self.host}:{self.port}")
        
        while True:
            data, address = self.socket.recvfrom(1024)
            print(f"Received from {address}: {data.decode('utf-8')}")
            
            # Send response back
            response = f"Echo: {data.decode('utf-8')}"
            self.socket.sendto(response.encode('utf-8'), address)

if __name__ == "__main__":
    server = UDPServer()
    server.start()
```

**Python UDP Client:**
```python
import socket

class UDPClient:
    def __init__(self, host='localhost', port=8080):
        self.host = host
        self.port = port
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    
    def send_message(self, message):
        try:
            # Send message
            self.socket.sendto(message.encode('utf-8'), (self.host, self.port))
            
            # Receive response
            response, server_address = self.socket.recvfrom(1024)
            print(f"Server response: {response.decode('utf-8')}")
            
        except Exception as e:
            print(f"Error: {e}")
        finally:
            self.socket.close()

if __name__ == "__main__":
    client = UDPClient()
    client.send_message("Hello, UDP Server!")
```

## DNS (Domain Name System)

### DNS Hierarchy
```
Root Level: .
Top Level Domains: .com, .org, .net
Second Level: example.com
Subdomains: www.example.com, mail.example.com
```

### DNS Record Types

| Record Type | Purpose | Example |
|-------------|---------|---------|
| A | IPv4 Address | example.com → 192.168.1.1 |
| AAAA | IPv6 Address | example.com → 2001:db8::1 |
| CNAME | Canonical Name | www → example.com |
| MX | Mail Exchange | example.com → mail.example.com |
| TXT | Text Records | SPF, DKIM records |
| NS | Name Server | example.com → ns1.example.com |

### DNS Resolution Process
```
1. Browser cache check
2. OS cache check
3. Resolver cache check
4. Root server query
5. TLD server query
6. Authoritative server query
7. Response returned to client
```

### DNS Implementation Examples

#### Python DNS Resolver
```python
import socket
import dns.resolver
import dns.reversename

class DNSResolver:
    def __init__(self):
        self.resolver = dns.resolver.Resolver()
    
    def resolve_a(self, domain):
        """Resolve A records (IPv4)"""
        try:
            answers = self.resolver.resolve(domain, 'A')
            return [str(rdata) for rdata in answers]
        except Exception as e:
            return f"Error: {e}"
    
    def resolve_aaaa(self, domain):
        """Resolve AAAA records (IPv6)"""
        try:
            answers = self.resolver.resolve(domain, 'AAAA')
            return [str(rdata) for rdata in answers]
        except Exception as e:
            return f"Error: {e}"
    
    def resolve_mx(self, domain):
        """Resolve MX records"""
        try:
            answers = self.resolver.resolve(domain, 'MX')
            return [f"{rdata.preference} {rdata.exchange}" for rdata in answers]
        except Exception as e:
            return f"Error: {e}"
    
    def reverse_dns(self, ip_address):
        """Perform reverse DNS lookup"""
        try:
            reversed_ip = dns.reversename.from_address(ip_address)
            answers = self.resolver.resolve(reversed_ip, 'PTR')
            return [str(rdata) for rdata in answers]
        except Exception as e:
            return f"Error: {e}"

# Usage example
if __name__ == "__main__":
    resolver = DNSResolver()
    
    domain = "google.com"
    print(f"A records for {domain}: {resolver.resolve_a(domain)}")
    print(f"AAAA records for {domain}: {resolver.resolve_aaaa(domain)}")
    print(f"MX records for {domain}: {resolver.resolve_mx(domain)}")
    
    ip = "8.8.8.8"
    print(f"Reverse DNS for {ip}: {resolver.reverse_dns(ip)}")
```

#### Simple DNS Server Implementation
```python
import socket
import struct

class SimpleDNSServer:
    def __init__(self):
        self.dns_records = {
            'example.com': '192.168.1.100',
            'www.example.com': '192.168.1.101',
            'mail.example.com': '192.168.1.102',
        }
    
    def parse_dns_query(self, data):
        """Parse DNS query and extract domain name"""
        # Skip DNS header (12 bytes)
        pos = 12
        domain_parts = []
        
        while True:
            length = data[pos]
            if length == 0:
                break
            domain_parts.append(data[pos+1:pos+1+length])
            pos += length + 1
        
        query_type = struct.unpack('!H', data[pos+1:pos+3])[0]
        return b'.'.join(domain_parts).decode(), query_type
    
    def build_dns_response(self, query_data, ip_address):
        """Build DNS response packet"""
        # Copy query ID and flags
        response = query_data[:2]  # ID
        response += b'\x81\x80'   # Flags (Standard response)
        response += query_data[4:6]  # QDCOUNT
        response += b'\x00\x01'   # ANCOUNT (1 answer)
        response += b'\x00\x00'   # NSCOUNT
        response += b'\x00\x00'   # ARCOUNT
        
        # Copy original question
        response += query_data[12:]
        
        # Add answer section
        response += b'\xc0\x0c'  # Pointer to domain name
        response += struct.pack('!H', 1)  # Type A
        response += struct.pack('!H', 1)  # Class IN
        response += struct.pack('!I', 60)  # TTL (60 seconds)
        
        # RDATA length and IP address
        response += struct.pack('!H', 4)  # RDLENGTH
        response += socket.inet_aton(ip_address)  # RDATA
        
        return response
    
    def start(self, port=53):
        """Start DNS server"""
        sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        sock.bind(('0.0.0.0', port))
        print(f"DNS Server listening on port {port}")
        
        while True:
            try:
                data, addr = sock.recvfrom(512)
                domain, query_type = self.parse_dns_query(data)
                
                print(f"DNS Query from {addr}: {domain} (Type: {query_type})")
                
                if domain in self.dns_records and query_type == 1:
                    ip = self.dns_records[domain]
                    response = self.build_dns_response(data, ip)
                    sock.sendto(response, addr)
                    print(f"Responded with: {ip}")
                else:
                    print(f"No record found for: {domain}")
                    
            except Exception as e:
                print(f"Error processing query: {e}")

if __name__ == "__main__":
    server = SimpleDNSServer()
    server.start()
```

## DHCP (Dynamic Host Configuration Protocol)

### DHCP Process (DORA)
```
Discover: Client broadcasts discover packet
Offer: Server responds with IP offer
Request: Client requests offered IP
Acknowledgment: Server confirms IP assignment
```

### DHCP Packet Structure
```
0                   1                   2                   3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|     op (1)    |   htype (1)   |   hlen (1)    |   hops (1)    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                            xid (4)                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           secs (2)            |           flags (2)           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          ciaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          yiaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          siaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          giaddr (4)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          chaddr (16)                          |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          sname (64)                           |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          file (128)                           |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                          options (variable)                   |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### DHCP Implementation Example

**Python DHCP Client Simulator:**
```python
import socket
import struct
import random

class DHCPClient:
    def __init__(self, interface='0.0.0.0'):
        self.interface = interface
        self.client_mac = self.generate_mac()
        
    def generate_mac(self):
        """Generate random MAC address"""
        return [random.randint(0x00, 0xff) for _ in range(6)]
    
    def create_dhcp_discover(self):
        """Create DHCP Discover packet"""
        # Ethernet header (simplified)
        # IP header (simplified)
        # UDP header
        # DHCP payload
        
        dhcp_packet = bytearray()
        
        # OP: Boot Request (1), HTYPE: Ethernet (1), HLEN: 6, HOPS: 0
        dhcp_packet.extend([0x01, 0x01, 0x06, 0x00])
        
        # XID: Random transaction ID
        dhcp_packet.extend(struct.pack('!I', random.randint(1, 0xffffffff)))
        
        # SECS: 0, FLAGS: 0
        dhcp_packet.extend(struct.pack('!HH', 0, 0))
        
        # CIADDR: 0.0.0.0 (Client IP)
        dhcp_packet.extend(struct.pack('!I', 0))
        
        # YIADDR: 0.0.0.0 (Your IP)
        dhcp_packet.extend(struct.pack('!I', 0))
        
        # SIADDR: 0.0.0.0 (Server IP)
        dhcp_packet.extend(struct.pack('!I', 0))
        
        # GIADDR: 0.0.0.0 (Gateway IP)
        dhcp_packet.extend(struct.pack('!I', 0))
        
        # CHADDR: Client MAC address (16 bytes)
        dhcp_packet.extend(self.client_mac)
        dhcp_packet.extend([0] * 10)  # Padding to 16 bytes
        
        # SNAME: Server name (64 bytes of zeros)
        dhcp_packet.extend([0] * 64)
        
        # FILE: Boot file name (128 bytes of zeros)
        dhcp_packet.extend([0] * 128)
        
        # Magic cookie
        dhcp_packet.extend([0x63, 0x82, 0x53, 0x63])
        
        # Options
        # DHCP Message Type: Discover (1)
        dhcp_packet.extend([53, 1, 1])
        
        # Parameter Request List
        dhcp_packet.extend([55, 4, 1, 3, 6, 42])
        
        # End option
        dhcp_packet.extend([255])
        
        return bytes(dhcp_packet)
    
    def send_dhcp_discover(self):
        """Send DHCP Discover packet"""
        try:
            # Create raw socket
            sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
            sock.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
            sock.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
            
            # Bind to any port
            sock.bind((self.interface, 68))
            
            # Create and send discover packet
            discover_packet = self.create_dhcp_discover()
            sock.sendto(discover_packet, ('<BROADCAST>', 67))
            
            print("DHCP Discover sent")
            print(f"Client MAC: {':'.join(f'{b:02x}' for b in self.client_mac)}")
            
            # Wait for response
            sock.settimeout(10.0)
            response, server = sock.recvfrom(1024)
            
            print(f"Received response from {server}")
            self.parse_dhcp_response(response)
            
        except socket.timeout:
            print("No DHCP response received")
        except Exception as e:
            print(f"Error: {e}")
        finally:
            sock.close()
    
    def parse_dhcp_response(self, data):
        """Parse DHCP response packet"""
        if len(data) < 240:
            print("Invalid DHCP response")
            return
        
        # Parse fixed fields
        opcode = data[0]
        xid = struct.unpack('!I', data[4:8])[0]
        your_ip = socket.inet_ntoa(data[16:20])
        server_ip = socket.inet_ntoa(data[20:24])
        
        print(f"DHCP Response - XID: {xid}, Your IP: {your_ip}, Server IP: {server_ip}")
        
        # Parse options
        options_start = 240
        while options_start < len(data):
            option_code = data[options_start]
            
            if option_code == 255:  # End option
                break
            elif option_code == 0:  # Pad option
                options_start += 1
                continue
            elif options_start + 1 < len(data):
                option_length = data[options_start + 1]
                option_data = data[options_start+2:options_start+2+option_length]
                
                if option_code == 53:  # Message Type
                    msg_type = option_data[0]
                    msg_types = {
                        1: "DISCOVER", 2: "OFFER", 3: "REQUEST", 
                        4: "DECLINE", 5: "ACK", 6: "NAK", 7: "RELEASE"
                    }
                    print(f"Message Type: {msg_types.get(msg_type, 'UNKNOWN')}")
                
                elif option_code == 1:  # Subnet Mask
                    subnet_mask = socket.inet_ntoa(option_data)
                    print(f"Subnet Mask: {subnet_mask}")
                
                elif option_code == 3:  # Router
                    router_ip = socket.inet_ntoa(option_data)
                    print(f"Router: {router_ip}")
                
                elif option_code == 6:  # DNS Server
                    dns_ips = []
                    for i in range(0, len(option_data), 4):
                        dns_ips.append(socket.inet_ntoa(option_data[i:i+4]))
                    print(f"DNS Servers: {', '.join(dns_ips)}")
                
                elif option_code == 51:  # IP Lease Time
                    lease_time = struct.unpack('!I', option_data)[0]
                    print(f"Lease Time: {lease_time} seconds")
                
                options_start += 2 + option_length

if __name__ == "__main__":
    client = DHCPClient()
    client.send_dhcp_discover()
```

## Routing

### Routing Tables
```bash
# Linux routing table example
# route -n or ip route show

# Example routing table:
# Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
# 0.0.0.0         192.168.1.1     0.0.0.0         UG    100    0        0 eth0
# 192.168.1.0     0.0.0.0         255.255.255.0   U     100    0        0 eth0
# 10.0.0.0        192.168.1.10    255.0.0.0       UG    0      0        0 eth0
```

### Routing Protocols

#### Distance Vector vs Link State
- **Distance Vector**: RIP, EIGRP
- **Link State**: OSPF, IS-IS

### Python Routing Simulator
```python
import networkx as nx
import matplotlib.pyplot as plt

class NetworkRouter:
    def __init__(self):
        self.graph = nx.Graph()
        self.routing_table = {}
    
    def add_node(self, node_name, interfaces=None):
        """Add a router node to the network"""
        self.graph.add_node(node_name)
        if interfaces:
            for interface, network in interfaces.items():
                self.graph.nodes[node_name][interface] = network
    
    def add_link(self, node1, node2, cost=1, interface1=None, interface2=None):
        """Add a link between two routers"""
        self.graph.add_edge(node1, node2, weight=cost)
        if interface1:
            self.graph[node1][node2]['interface1'] = interface1
        if interface2:
            self.graph[node1][node2]['interface2'] = interface2
    
    def calculate_routing_table(self, source_router):
        """Calculate routing table using Dijkstra's algorithm"""
        try:
            # Calculate shortest paths
            paths = nx.single_source_dijkstra_path(self.graph, source_router)
            distances = nx.single_source_dijkstra_path_length(self.graph, source_router)
            
            routing_table = {}
            
            for destination in self.graph.nodes():
                if destination != source_router:
                    path = paths[destination]
                    next_hop = path[1] if len(path) > 1 else destination
                    cost = distances[destination]
                    
                    # Find outgoing interface
                    outgoing_interface = self.find_outgoing_interface(source_router, next_hop)
                    
                    routing_table[destination] = {
                        'next_hop': next_hop,
                        'interface': outgoing_interface,
                        'cost': cost,
                        'path': ' -> '.join(path)
                    }
            
            self.routing_table[source_router] = routing_table
            return routing_table
            
        except Exception as e:
            print(f"Error calculating routing table: {e}")
            return {}
    
    def find_outgoing_interface(self, source, next_hop):
        """Find the interface to use for reaching next hop"""
        if self.graph.has_edge(source, next_hop):
            return self.graph[source][next_hop].get('interface1', 'eth0')
        return 'unknown'
    
    def display_network_topology(self):
        """Display network topology graphically"""
        plt.figure(figsize=(12, 8))
        pos = nx.spring_layout(self.graph)
        
        # Draw nodes
        nx.draw_networkx_nodes(self.graph, pos, node_size=2000, node_color='lightblue')
        
        # Draw edges with weights
        edge_labels = nx.get_edge_attributes(self.graph, 'weight')
        nx.draw_networkx_edges(self.graph, pos)
        nx.draw_networkx_edge_labels(self.graph, pos, edge_labels=edge_labels)
        
        # Draw labels
        nx.draw_networkx_labels(self.graph, pos, font_size=12, font_family='sans-serif')
        
        plt.title("Network Topology")
        plt.axis('off')
        plt.tight_layout()
        plt.show()
    
    def display_routing_table(self, router):
        """Display routing table for a specific router"""
        if router in self.routing_table:
            print(f"\nRouting Table for {router}:")
            print("-" * 80)
            print(f"{'Destination':<15} {'Next Hop':<15} {'Interface':<12} {'Cost':<6} {'Path':<30}")
            print("-" * 80)
            
            for dest, info in self.routing_table[router].items():
                print(f"{dest:<15} {info['next_hop']:<15} {info['interface']:<12} {info['cost']:<6} {info['path']:<30}")
        else:
            print(f"No routing table calculated for {router}")

# Usage Example
if __name__ == "__main__":
    # Create network router instance
    router = NetworkRouter()
    
    # Add routers
    router.add_node('RouterA', {'eth0': '192.168.1.1/24', 'eth1': '10.0.0.1/24'})
    router.add_node('RouterB', {'eth0': '192.168.1.2/24', 'eth1': '172.16.0.1/24'})
    router.add_node('RouterC', {'eth0': '10.0.0.2/24', 'eth1': '172.16.0.2/24'})
    router.add_node('RouterD', {'eth0': '192.168.2.1/24', 'eth1': '10.0.0.3/24'})
    
    # Add links with costs
    router.add_link('RouterA', 'RouterB', cost=1, interface1='eth0', interface2='eth0')
    router.add_link('RouterA', 'RouterC', cost=2, interface1='eth1', interface2='eth0')
    router.add_link('RouterB', 'RouterC', cost=1, interface1='eth1', interface2='eth1')
    router.add_link('RouterC', 'RouterD', cost=3, interface1='eth1', interface2='eth1')
    
    # Calculate and display routing tables
    for rtr in ['RouterA', 'RouterB', 'RouterC', 'RouterD']:
        router.calculate_routing_table(rtr)
        router.display_routing_table(rtr)
    
    # Display network topology
    router.display_network_topology()
```

## Switching

### MAC Address Table
```python
class EthernetSwitch:
    def __init__(self, name, port_count=8):
        self.name = name
        self.ports = {i: {'device': None, 'mac': None} for i in range(1, port_count + 1)}
        self.mac_table = {}  # MAC -> Port mapping
        self.frame_count = 0
    
    def connect_device(self, port, device_mac, device_name=None):
        """Connect a device to a switch port"""
        if port in self.ports:
            self.ports[port]['mac'] = device_mac
            self.ports[port]['device'] = device_name or f"Device_{device_mac}"
            self.mac_table[device_mac] = port
            print(f"Connected {self.ports[port]['device']} to port {port}")
        else:
            print(f"Invalid port: {port}")
    
    def disconnect_device(self, port):
        """Disconnect a device from a switch port"""
        if port in self.ports and self.ports[port]['mac']:
            mac = self.ports[port]['mac']
            del self.mac_table[mac]
            self.ports[port]['mac'] = None
            self.ports[port]['device'] = None
            print(f"Disconnected device from port {port}")
    
    def forward_frame(self, source_mac, dest_mac, data):
        """Forward an Ethernet frame"""
        self.frame_count += 1
        print(f"\nFrame #{self.frame_count}:")
        print(f"Source: {source_mac}, Destination: {dest_mac}")
        print(f"Data: {data}")
        
        # Learn source MAC address
        if source_mac not in self.mac_table:
            # Find which port this frame came from
            for port, info in self.ports.items():
                if info['mac'] == source_mac:
                    self.mac_table[source_mac] = port
                    print(f"Learned: {source_mac} -> Port {port}")
                    break
        
        # Forward frame
        if dest_mac in self.mac_table:
            # Unicast - send to specific port
            dest_port = self.mac_table[dest_mac]
            print(f"Unicast: Forwarding to Port {dest_port}")
            return dest_port
        else:
            # Broadcast - send to all ports except source
            source_port = self.mac_table.get(source_mac)
            print("Broadcast: Flooding to all ports")
            ports_to_flood = [p for p in self.ports.keys() if p != source_port]
            return ports_to_flood
    
    def display_mac_table(self):
        """Display the MAC address table"""
        print(f"\nMAC Address Table for {self.name}:")
        print("-" * 50)
        print(f"{'MAC Address':<20} {'Port':<10} {'Device':<20}")
        print("-" * 50)
        for mac, port in self.mac_table.items():
            device_name = self.ports[port]['device']
            print(f"{mac:<20} {port:<10} {device_name:<20}")
    
    def display_port_status(self):
        """Display port status"""
        print(f"\nPort Status for {self.name}:")
        print("-" * 60)
        print(f"{'Port':<6} {'Status':<10} {'MAC Address':<20} {'Device':<20}")
        print("-" * 60)
        for port, info in self.ports.items():
            status = "Connected" if info['mac'] else "Disconnected"
            mac = info['mac'] or "None"
            device = info['device'] or "None"
            print(f"{port:<6} {status:<10} {mac:<20} {device:<20}")

# Usage Example
if __name__ == "__main__":
    # Create a switch
    switch = EthernetSwitch("Switch1", 6)
    
    # Connect devices
    switch.connect_device(1, "AA:BB:CC:DD:EE:01", "PC1")
    switch.connect_device(2, "AA:BB:CC:DD:EE:02", "PC2")
    switch.connect_device(3, "AA:BB:CC:DD:EE:03", "PC3")
    switch.connect_device(4, "AA:BB:CC:DD:EE:04", "Server1")
    
    # Display initial status
    switch.display_port_status()
    switch.display_mac_table()
    
    # Simulate network traffic
    frames = [
        ("AA:BB:CC:DD:EE:01", "AA:BB:CC:DD:EE:04", "HTTP Request"),
        ("AA:BB:CC:DD:EE:04", "AA:BB:CC:DD:EE:01", "HTTP Response"),
        ("AA:BB:CC:DD:EE:02", "FF:FF:FF:FF:FF:FF", "ARP Request"),
        ("AA:BB:CC:DD:EE:03", "AA:BB:CC:DD:EE:02", "Ping Request"),
    ]
    
    for source, dest, data in frames:
        switch.forward_frame(source, dest, data)
    
    # Display final MAC table
    switch.display_mac_table()
```

## Firewalls

### Firewall Types
1. **Packet Filtering**: Basic IP/Port filtering
2. **Stateful Inspection**: Track connection state
3. **Application-Level**: Deep packet inspection
4. **Next-Generation**: Integrated threat protection

### Python Firewall Simulator
```python
import re
from datetime import datetime, timedelta
from collections import defaultdict, deque

class FirewallRule:
    def __init__(self, rule_id, action, protocol, src_ip, src_port, 
                 dst_ip, dst_port, description=""):
        self.rule_id = rule_id
        self.action = action  # 'ALLOW' or 'DENY'
        self.protocol = protocol.upper()
        self.src_ip = src_ip
        self.src_port = src_port
        self.dst_ip = dst_ip
        self.dst_port = dst_port
        self.description = description
        self.hit_count = 0
    
    def match(self, protocol, src_ip, src_port, dst_ip, dst_port):
        """Check if packet matches this rule"""
        # Protocol match
        if self.protocol != 'ANY' and self.protocol != protocol.upper():
            return False
        
        # Source IP match (supports CIDR notation)
        if not self._ip_match(src_ip, self.src_ip):
            return False
        
        # Source port match
        if not self._port_match(src_port, self.src_port):
            return False
        
        # Destination IP match
        if not self._ip_match(dst_ip, self.dst_ip):
            return False
        
        # Destination port match
        if not self._port_match(dst_port, self.dst_port):
            return False
        
        self.hit_count += 1
        return True
    
    def _ip_match(self, ip, rule_ip):
        """Check IP address match with CIDR support"""
        if rule_ip == 'ANY':
            return True
        
        if '/' in rule_ip:
            # CIDR notation
            network_ip, prefix = rule_ip.split('/')
            prefix = int(prefix)
            return self._ip_in_cidr(ip, network_ip, prefix)
        else:
            # Exact IP match
            return ip == rule_ip
    
    def _ip_in_cidr(self, ip, network_ip, prefix):
        """Check if IP is in CIDR network"""
        ip_int = self._ip_to_int(ip)
        network_int = self._ip_to_int(network_ip)
        mask = (0xFFFFFFFF << (32 - prefix)) & 0xFFFFFFFF
        return (ip_int & mask) == (network_int & mask)
    
    def _ip_to_int(self, ip):
        """Convert IP address to integer"""
        octets = ip.split('.')
        return (int(octets[0]) << 24) + (int(octets[1]) << 16) + \
               (int(octets[2]) << 8) + int(octets[3])
    
    def _port_match(self, port, rule_port):
        """Check port match"""
        if rule_port == 'ANY':
            return True
        
        if '-' in rule_port:
            # Port range
            start, end = map(int, rule_port.split('-'))
            return start <= port <= end
        else:
            # Single port
            return port == int(rule_port)
    
    def __str__(self):
        return (f"Rule {self.rule_id}: {self.action} {self.protocol} "
                f"{self.src_ip}:{self.src_port} -> {self.dst_ip}:{self.dst_port} "
                f"({self.description}) - Hits: {self.hit_count}")

class StatefulFirewall:
    def __init__(self):
        self.rules = []
        self.connections = {}  # Track active connections
        self.rule_counter = 1
        self.packet_count = 0
        self.blocked_count = 0
        self.connection_timeout = 300  # 5 minutes
        
        # Rate limiting
        self.rate_limits = defaultdict(lambda: deque(maxlen=100))
        self.rate_limit_threshold = 10  # packets per second
        
        # Add default deny rule
        self.add_rule('DENY', 'ANY', 'ANY', 'ANY', 'ANY', 'ANY', 'Default Deny')
    
    def add_rule(self, action, protocol, src_ip, src_port, dst_ip, dst_port, description=""):
        """Add a new firewall rule"""
        rule = FirewallRule(self.rule_counter, action, protocol, 
                           src_ip, src_port, dst_ip, dst_port, description)
        self.rules.append(rule)
        self.rule_counter += 1
        return rule
    
    def insert_rule(self, position, action, protocol, src_ip, src_port, 
                   dst_ip, dst_port, description=""):
        """Insert rule at specific position"""
        rule = FirewallRule(self.rule_counter, action, protocol,
                           src_ip, src_port, dst_ip, dst_port, description)
        self.rules.insert(position - 1, rule)
        self.rule_counter += 1
        return rule
    
    def remove_rule(self, rule_id):
        """Remove a rule by ID"""
        self.rules = [r for r in self.rules if r.rule_id != rule_id]
    
    def check_rate_limit(self, src_ip):
        """Check if source IP exceeds rate limit"""
        now = datetime.now()
        self.rate_limits[src_ip].append(now)
        
        # Remove old entries (older than 1 second)
        one_second_ago = now - timedelta(seconds=1)
        while (self.rate_limits[src_ip] and 
               self.rate_limits[src_ip][0] < one_second_ago):
            self.rate_limits[src_ip].popleft()
        
        return len(self.rate_limits[src_ip]) > self.rate_limit_threshold
    
    def update_connections(self, protocol, src_ip, src_port, dst_ip, dst_port):
        """Update connection tracking table"""
        connection_key = f"{protocol}:{src_ip}:{src_port}:{dst_ip}:{dst_port}"
        reverse_key = f"{protocol}:{dst_ip}:{dst_port}:{src_ip}:{src_port}"
        
        # Check if this is a response to an existing connection
        if reverse_key in self.connections:
            # Allow response traffic
            self.connections[connection_key] = datetime.now()
            return True
        
        # New connection attempt
        self.connections[connection_key] = datetime.now()
        return False
    
    def cleanup_old_connections(self):
        """Remove expired connections"""
        now = datetime.now()
        expired = []
        
        for key, timestamp in self.connections.items():
            if (now - timestamp).seconds > self.connection_timeout:
                expired.append(key)
        
        for key in expired:
            del self.connections[key]
    
    def process_packet(self, protocol, src_ip, src_port, dst_ip, dst_port, payload=""):
        """Process a network packet through the firewall"""
        self.packet_count += 1
        self.cleanup_old_connections()
        
        # Check rate limiting
        if self.check_rate_limit(src_ip):
            print(f"Rate limit exceeded for {src_ip} - Packet blocked")
            self.blocked_count += 1
            return False
        
        # Stateful inspection for TCP
        if protocol.upper() == 'TCP':
            is_established = self.update_connections(protocol, src_ip, src_port, dst_ip, dst_port)
            if is_established:
                # Allow established connections regardless of rules
                print(f"Allowed established connection: {src_ip}:{src_port} -> {dst_ip}:{dst_port}")
                return True
        
        # Check rules in order
        for rule in self.rules:
            if rule.match(protocol, src_ip, src_port, dst_ip, dst_port):
                if rule.action == 'ALLOW':
                    print(f"Allowed by rule {rule.rule_id}: {src_ip}:{src_port} -> {dst_ip}:{dst_port}")
                    # Update connections for allowed new connections
                    if protocol.upper() == 'TCP' and 'SYN' in payload:
                        self.update_connections(protocol, src_ip, src_port, dst_ip, dst_port)
                    return True
                else:
                    print(f"Blocked by rule {rule.rule_id}: {src_ip}:{src_port} -> {dst_ip}:{dst_port}")
                    self.blocked_count += 1
                    return False
        
        # Should not reach here due to default deny rule
        print(f"Blocked (no rule match): {src_ip}:{src_port} -> {dst_ip}:{dst_port}")
        self.blocked_count += 1
        return False
    
    def display_rules(self):
        """Display all firewall rules"""
        print("\nFirewall Rules:")
        print("=" * 100)
        for rule in self.rules:
            print(rule)
    
    def display_statistics(self):
        """Display firewall statistics"""
        print(f"\nFirewall Statistics:")
        print(f"Total packets processed: {self.packet_count}")
        print(f"Packets blocked: {self.blocked_count}")
        print(f"Packets allowed: {self.packet_count - self.blocked_count}")
        print(f"Active connections: {len(self.connections)}")
        print(f"Block rate: {(self.blocked_count/self.packet_count*100):.1f}%")
    
    def display_connections(self):
        """Display active connections"""
        print("\nActive Connections:")
        print("=" * 80)
        for key, timestamp in self.connections.items():
            age = (datetime.now() - timestamp).seconds
            print(f"{key} - Age: {age}s")

# Usage Example
if __name__ == "__main__":
    # Create firewall
    firewall = StatefulFirewall()
    
    # Add firewall rules
    firewall.add_rule('ALLOW', 'TCP', '192.168.1.0/24', 'ANY', 'ANY', '80', 'HTTP from internal')
    firewall.add_rule('ALLOW', 'TCP', '192.168.1.0/24', 'ANY', 'ANY', '443', 'HTTPS from internal')
    firewall.add_rule('ALLOW', 'TCP', '192.168.1.100', 'ANY', 'ANY', '22', 'SSH from admin PC')
    firewall.add_rule('ALLOW', 'UDP', '192.168.1.0/24', 'ANY', '8.8.8.8', '53', 'DNS to Google')
    firewall.add_rule('DENY', 'TCP', 'ANY', 'ANY', '192.168.1.50', '22', 'Block SSH to server')
    firewall.add_rule('ALLOW', 'ICMP', '192.168.1.0/24', 'ANY', 'ANY', 'ANY', 'Ping from internal')
    
    # Display rules
    firewall.display_rules()
    
    # Simulate network traffic
    test_packets = [
        ('TCP', '192.168.1.10', 54321, '93.184.216.34', 80, 'SYN'),
        ('TCP', '93.184.216.34', 80, '192.168.1.10', 54321, 'SYN-ACK'),
        ('TCP', '192.168.1.10', 54322, '192.168.1.50', 22, 'SYN'),
        ('UDP', '192.168.1.20', 12345, '8.8.8.8', 53, 'DNS Query'),
        ('ICMP', '192.168.1.30', 0, '8.8.8.8', 0, 'Ping'),
        ('TCP', '10.0.0.5', 54321, '192.168.1.100', 80, 'SYN'),
    ]
    
    print("\nProcessing test packets:")
    print("=" * 60)
    
    for packet in test_packets:
        protocol, src_ip, src_port, dst_ip, dst_port, payload = packet
        result = firewall.process_packet(protocol, src_ip, src_port, dst_ip, dst_port, payload)
        print(f"Result: {'ALLOWED' if result else 'BLOCKED'}")
    
    # Display statistics and connections
    firewall.display_statistics()
    firewall.display_connections()
```

## Practical Labs & Examples

### Network Scanner Implementation

```python
import socket
import threading
from concurrent.futures import ThreadPoolExecutor
import ipaddress

class NetworkScanner:
    def __init__(self, timeout=1, max_workers=100):
        self.timeout = timeout
        self.max_workers = max_workers
        self.results = []
    
    def tcp_scan(self, target, port):
        """Perform TCP connect scan on specific port"""
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
                sock.settimeout(self.timeout)
                result = sock.connect_ex((target, port))
                if result == 0:
                    service = self.get_service_name(port)
                    return (port, 'open', service)
                else:
                    return (port, 'closed', '')
        except Exception as e:
            return (port, 'error', str(e))
    
    def udp_scan(self, target, port):
        """Perform UDP scan on specific port"""
        try:
            with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
                sock.settimeout(self.timeout)
                sock.sendto(b'', (target, port))
                sock.recvfrom(1024)
                return (port, 'open', 'UDP')
        except socket.timeout:
            # Might be open or filtered
            return (port, 'open|filtered', 'UDP')
        except Exception:
            return (port, 'closed', 'UDP')
    
    def get_service_name(self, port):
        """Get service name for common ports"""
        common_ports = {
            21: 'FTP', 22: 'SSH', 23: 'Telnet', 25: 'SMTP',
            53: 'DNS', 80: 'HTTP', 110: 'POP3', 143: 'IMAP',
            443: 'HTTPS', 993: 'IMAPS', 995: 'POP3S',
            3306: 'MySQL', 3389: 'RDP', 5432: 'PostgreSQL'
        }
        return common_ports.get(port, 'Unknown')
    
    def scan_ports(self, target, ports, protocol='TCP'):
        """Scan multiple ports on a target"""
        print(f"Scanning {target} on ports {ports}...")
        
        with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            if protocol.upper() == 'TCP':
                results = executor.map(lambda p: self.tcp_scan(target, p), ports)
            else:
                results = executor.map(lambda p: self.udp_scan(target, p), ports)
            
            open_ports = []
            for result in results:
                if result[1] == 'open':
                    open_ports.append(result)
                    print(f"Port {result[0]}: {result[1]} ({result[2]})")
            
            return open_ports
    
    def ping_sweep(self, network):
        """Perform ping sweep on a network"""
        print(f"Ping sweeping network: {network}")
        live_hosts = []
        
        def ping_host(ip):
            try:
                with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
                    sock.settimeout(1)
                    result = sock.connect_ex((str(ip), 80))
                    if result == 0:
                        live_hosts.append(str(ip))
                        print(f"Host alive: {ip}")
            except:
                pass
        
        network_obj = ipaddress.ip_network(network, strict=False)
        
        with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            executor.map(ping_host, network_obj.hosts())
        
        return live_hosts

# Usage Example
if __name__ == "__main__":
    scanner = NetworkScanner()
    
    # Ping sweep example
    network = "192.168.1.0/24"
    live_hosts = scanner.ping_sweep(network)
    print(f"Found {len(live_hosts)} live hosts")
    
    # Port scan example
    target = "127.0.0.1"
    common_ports = [21, 22, 23, 25, 53, 80, 110, 143, 443, 993, 995, 3306, 3389, 5432]
    open_ports = scanner.scan_ports(target, common_ports)
    print(f"Found {len(open_ports)} open ports on {target}")
```

## Troubleshooting Guide

### Common Network Issues & Solutions

#### 1. Connectivity Issues
```bash
# Check physical connectivity
ping 8.8.8.8
ping google.com

# Check DNS resolution
nslookup google.com
dig google.com

# Check routing
traceroute google.com
tracepath google.com

# Check network configuration
ip addr show
ip route show
```

#### 2. DNS Issues
```bash
# Clear DNS cache (Linux)
sudo systemd-resolve --flush-caches

# Clear DNS cache (Windows)
ipconfig /flushdns

# Test different DNS servers
nslookup google.com 8.8.8.8
nslookup google.com 1.1.1.1
```

#### 3. Firewall Issues
```bash
# Check firewall status (Linux)
sudo ufw status
sudo iptables -L

# Check listening ports
netstat -tuln
ss -tuln

# Test port accessibility
telnet hostname port
nc -zv hostname port
```

### Network Diagnostic Tools

#### Python Network Diagnostic Script
```python
import subprocess
import platform
import socket

class NetworkDiagnostic:
    def __init__(self):
        self.system = platform.system().lower()
    
    def run_command(self, command):
        """Run system command and return output"""
        try:
            result = subprocess.run(command, shell=True, capture_output=True, text=True)
            return result.stdout, result.stderr, result.returncode
        except Exception as e:
            return "", str(e), 1
    
    def check_internet_connectivity(self):
        """Check basic internet connectivity"""
        print("Checking internet connectivity...")
        
        # Ping Google DNS
        if self.system == "windows":
            cmd = "ping -n 4 8.8.8.8"
        else:
            cmd = "ping -c 4 8.8.8.8"
        
        stdout, stderr, returncode = self.run_command(cmd)
        if returncode == 0:
            print("✓ Internet connectivity: OK")
            return True
        else:
            print("✗ Internet connectivity: FAILED")
            return False
    
    def check_dns_resolution(self):
        """Check DNS resolution"""
        print("Checking DNS resolution...")
        
        try:
            ip = socket.gethostbyname("google.com")
            print(f"✓ DNS resolution: OK (google.com -> {ip})")
            return True
        except socket.gaierror:
            print("✗ DNS resolution: FAILED")
            return False
    
    def check_local_network(self):
        """Check local network configuration"""
        print("Checking local network configuration...")
        
        try:
            hostname = socket.gethostname()
            local_ip = socket.gethostbyname(hostname)
            
            print(f"Hostname: {hostname}")
            print(f"Local IP: {local_ip}")
            
            # Get default gateway
            if self.system == "windows":
                cmd = "ipconfig | findstr /i \"gateway\""
            else:
                cmd = "ip route | grep default"
            
            stdout, stderr, returncode = self.run_command(cmd)
            if stdout:
                print(f"Default Gateway: {stdout.strip()}")
            
            return True
        except Exception as e:
            print(f"✗ Local network check failed: {e}")
            return False
    
    def check_open_ports(self, host="localhost", ports=[80, 443, 22, 21]):
        """Check if common ports are open"""
        print(f"Checking open ports on {host}...")
        
        open_ports = []
        for port in ports:
            try:
                with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
                    sock.settimeout(2)
                    result = sock.connect_ex((host, port))
                    if result == 0:
                        open_ports.append(port)
                        print(f"✓ Port {port}: OPEN")
                    else:
                        print(f"✗ Port {port}: CLOSED")
            except Exception as e:
                print(f"✗ Port {port}: ERROR ({e})")
        
        return open_ports
    
    def run_full_diagnostic(self):
        """Run complete network diagnostic"""
        print("=" * 50)
        print("NETWORK DIAGNOSTIC TOOL")
        print("=" * 50)
        
        results = {
            'internet': self.check_internet_connectivity(),
            'dns': self.check_dns_resolution(),
            'local_network': self.check_local_network(),
            'open_ports': self.check_open_ports()
        }
        
        print("\n" + "=" * 50)
        print("DIAGNOSTIC SUMMARY")
        print("=" * 50)
        
        for test, result in results.items():
            status = "PASS" if result else "FAIL"
            print(f"{test.upper():<15}: {status}")
        
        return all(results.values())

# Usage
if __name__ == "__main__":
    diagnostic = NetworkDiagnostic()
    diagnostic.run_full_diagnostic()
```

This comprehensive networking guide covers fundamental concepts through advanced implementations with practical examples. The material progresses from basic protocol understanding to sophisticated network programming and troubleshooting techniques.