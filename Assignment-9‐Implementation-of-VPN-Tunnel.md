**Experiment 9**

**9 - Implementation of VPN Tunnel**

**2 Task 1: Network Setup**

Followed the instructions, and set-up the VM

* https://seedsecuritylabs.org/Labs_16.04/Networking/VPN_Tunnel/
* https://seedsecuritylabs.org/Labs_16.04/Documents/SEEDVM_VirtualBoxManual.pdf

Create three VMs

Cloned three virtual machines, 

1. Client/Host U
2. Host V
3. Server

Configured Static IP address

![static ip](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/9f746c4b-4b39-4565-8cde-68a61ce0677c)

Checking the ping commands to all the IP

![ping server](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/e0aed2ba-6272-4430-a3e8-532430a220d4)

![ping server2](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/05156517-aefd-47de-9489-fefcf14cce05)

The devices are not connecting since that are not on the same network.

**Task 2: Create and Configure TUN Interface**

**Task 2.a: Name of the Interface**

````
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack(’16sH’, b’ lin%d’, IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
while True:
time.sleep(10)
````

![4](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/7ccd3a39-bf16-4ab0-a9a1-25e0aeb778c3)

the above code create a new TUN interface Saba0 ip address | grep lin0

![5](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/ee0f7289-3b05-4962-a2c5-ff261de1aa60)

**Task 2.b: Set up the TUN Interface**


````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

while True:
time.sleep(10)
# Your packet processing logic can go here
````

![6](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/e48c8cd5-d5bb-4cf4-a48f-618149100de0)

![7](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/b89e4ab2-e02e-4313-8da3-a878c397fb75)

In the first line, UP, LOWER_UP indicates that the Saba2 tunnel interface is enabled,and the device is connected to the network.

The last line indicates that the IP address subnet 192.168.53.99/24 was assigned tothe tun interface.

**Task 2.c: Read from the TUN Interface**

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
while True:
try:

# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Process the packet using Scapy
ip = IP(packet)

# Add your packet processing logic here
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

![8](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/8b78e03e-66d3-4339-bcda-34ada6a9c7a5)

Please run the revised lin.py program on Host U, configure the TUN interface accordingly, and then conduct the following experiments. Please describe your observations:

=> On Host U, ping a host in the 192.168.53.0/24 network. What are printed out by the lin.py program? What has happened? Why?

At the same time, tun.py prints IP / ICMP 192.168.53.99 > 192.168.53.20 echo- request 0 / Raw as seen below.

**Task 2.d: Write to the TUN Interface**

After getting a packet from the TUN interface, if this packet is an ICMP echo request packet, construct a corresponding echo reply packet and write it to the TUN interface. Please provide evidence to show that the code works as expected.

the above process can be done by using this code
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Function to check if a packet is an ICMP echo reques
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False

# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
pkt_in = IP(bytes_in)
ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
pkt_out = ip_out / pkt_in.payload
pkt_out[ICMP].type = 0
return bytes(pkt_out)
while True:
try:

# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):

# Create an ICMP echo reply packet
reply_bytes = create_icmp_reply(packet)

# Write the reply to the tun interface
os.write(tun, reply_bytes)
else:

# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

![9](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/38dbb170-9405-41ec-acfa-45a7ed3dc3a8)

Instead of writing an IP packet to the interface, write some arbitrary data to the interface, and report your observation.

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
while True:
try:

# Get a packet from the tun interface
packet = os.read(tun, 2048)

# Check if the packet is an ICMP echo request
if check_icmp_req(packet):

# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:

# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````




![10](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/5321de41-0801-4841-8067-b75b06d8bc0c)




When sudo python3 task26.py is run, WireShark can be used to capture the packets in lin0 interface. After ping 192.168.53.20 is executed in a new terminal, WireShark logs the following packets:

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/1e036e8a-8e63-45c2-986d-003ad5a78eee)

Based on the above, it can be observed that because arbitrary data instead of IP packets were written to the interface, the bytes written to the tunnel were not valid and the request pings do not receive responses.

Task 3: Send the IP Packet to VPN Server Through a Tunnel

On Host U, a host in 192.168.53.0/24 , 192.168.53.20 was pinged as seen below.

![11](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/c3b4023b-7029-45ac-823e-104c90e7c73f)

As seen, the packets are transmitted but there were no ICMP echo reply packets. At the same time, Inside: 192.168.53.99 --> 192.168.53.20 statements are printed on the VPN Server as seen below.

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/e24f94ef-1b56-4144-a4fb-f7bd5e059c43)

Our ultimate goal is to access the hosts inside the private network 192.168.60.0/24 using the tunnel. Let us ping Host V, and see whether the ICMP packet is sent to VPN Server through the tunnel. If not, what are the problems?

On Host U, a host in 192.168.60.0/24 , 192.168.60.20 , is pinged as shown below. Note that suz_client.py should still be running in a separate terminal.

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/cea0aa6a-3529-428f-810b-78c5528d09b4)

However, the VPN Server does not receive the packets and thus the suz_server.py script does not output anything as seen below.

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/b30b9e08-2e18-41ed-8eb4-91d784920619)

we need to solve this problem, so the ping packet can be sent through the tunnel. This is done through routing, i.e., packets going to the 192.168.60.0/24 network should be routed to the TUN interface and be given to the suz_client.py program.

In tun_client.py , the following line can be added to route packets meant for 192.168.60.0/24 through the lin0 tunnel.

os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

since i incorporated this command in the code itself i omitted this On Host U, after the routing is done, 192.168.60.20 is pinged again as shown below

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/dd470137-103c-43f1-9c42-d90f1082c123)

On the VPN Server, we can now see that the ICMP packets are received as shown below.

Transferring of ICMP to the internal network

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Configuration for the VPN Server
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Create a UDP socket for sending data
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
pkt_in = IP(bytes_in)
ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
pkt_out = ip_out / pkt_in.payload
pkt_out[ICMP].type = 0
return bytes(pkt_out)
try:
while True:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Create an ICMP echo reply packet
reply_bytes = create_icmp_reply(packet)
# Write the reply to the tun interface
os.write(tun, reply_bytes)
else:
# Send the packet via the tunnel using UDP
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
time.sleep(1) # Adjust the sleep time as needed
except Exception as e:
print(f"Error processing packet: {e}")
finally:
# Close the resources when done
os.close(tun)
sock.close()
````

after this we will use the other client.py code to send ICMP packet to the internal network 192.168.60.1

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))
# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))
# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False
# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number
# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:
# Get a packet from the tun interface
packet = os.read(tun, 2048)
# Check if the packet is an ICMP echo request
if check_icmp_req(packet):
# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:
# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())
# Send the packet via the tunnel
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

server program
server program for task 3

````
#!/usr/bin/python3
import socket
from scapy.all import *

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
data, (ip, port) = sock.recvfrom(2048)
print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
pkt = IP(data)
print("Inside: {} --> {}".format(pkt.src, pkt.dst))
````

Task 4: Set Up the VPN Server

Please modify suz_server.py, so it can do the following:

Create a TUN interface and configure it.

# client
````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:

# Get a packet from the tun interface
packet = os.read(tun, 2048)

# Check if the packet is an ICMP echo request
if check_icmp_req(packet):

# Write arbitrary data to the tun interface
os.write(tun, bytes("arbitrary data", encoding="utf-8"))
else:

# Process the packet using Scapy
ip = IP(packet)
print(ip.summary())

# Send the packet via the tunnel
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

## server
````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
from scapy.all import *

# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090

# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))

# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))
while True:
try:
data, (ip, port) = sock.recvfrom(2048)
print("{}:{} --> {}:{}".format(ip, port, SERVER_IP, PORT))
pkt = IP(data)
print("Inside: {} --> {}".format(pkt.src, pkt.dst))

# Write the packet to the TUN interface
os.write(tun, bytes(pkt))
except Exception as e:
print(f"Error processing packet: {e}")
````

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/fd56ed6f-e5b4-4b7f-a94d-ff7747c7fed5)

As seen, Host V receives the echo request packets from the Host U / VPN Client, meaning that the task was performed successfully.

Task 5: Handling Traffic in Both Directions

On Host V, the default gateway has to be set as the Gateway with the following command:

server code
````
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
import select
from scapy.all import *

# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98" # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4" # VPN Server's IP on NAT Network
PORT = 9090

# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))

# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))
ip = "10.0.2.15" # NAT Network IP for VPN Client
while True:

# This will block until at least one interface is ready
ready, _, _ = select.select([sock, tun], [], [])
for fd in ready:
if fd is sock:
data, (ip, port) = sock.recvfrom(2048)
pkt = IP(data)
print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
os.write(tun, data)
if fd is tun:
packet = os.read(tun, 2048)
pkt = IP(packet)
print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
sock.sendto(packet, (ip, port))
````

client code

````
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
import select
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
pkt_in = IP(bytes_in)
if ICMP in pkt_in and pkt_in[ICMP].type == 8:
return True
return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4" # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
while True:
try:

# This will block until at least one interface is ready
ready, _, _ = select.select([sock, tun], [], [])
for fd in ready:
if fd is sock:
data, (ip, port) = sock.recvfrom(2048)
pkt = IP(data)
print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
os.write(tun, bytes(pkt))
if fd is tun:
packet = os.read(tun, 2048)
pkt = IP(packet)
print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
sock.sendto(packet, (SERVER_IP, SERVER_PORT))
except Exception as e:
print(f"Error processing packet: {e}")
time.sleep(1) # Adjust the sleep time as needed
````

Executing the server command in the gateway and do the same for the host U
on host U

after that open a telnet connection on host U by typing the command telnet 192.168.60.101

(note: in this scenario we are going to access host_V shell on host_U using telnet the ip address 192.168.60.101 is the internal gateway address of Host_V)

from the above we can access the host_v shell

wireshark was captured on all the the devices host_u, gateway, host_v to check the packet flow on from host_u to host_v and return traffic from host_v to host_u via the gateway

packet captured on host_u

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/af8590be-468f-4fbd-84a3-208eccd8e272)

packet captured on gateway

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/be37e86f-4a1f-463b-941a-6e5e462edc0b)

packet captured on host_v

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/601060d5-4595-44fc-811b-bca33c5c93e9)

the communication is flawless and all the packets are flowing correctly as per the observations

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/38599d4b-a145-4fb7-af28-2ad07fa0ae7e)

![image](https://github.com/sabu4947/Assignment-9-Implementation-of-VPN-Tunnel/assets/54542719/1283ecfe-8cc3-4010-ac79-4f01e0cd722d)














