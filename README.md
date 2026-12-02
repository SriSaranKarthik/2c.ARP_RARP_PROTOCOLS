# 2c. SIMULATING ARP / RARP PROTOCOLS

## AIM

To write a Python program for simulating ARP protocols using TCP.

## ALGORITHM

### Client:

1. Start the program.
2. Using socket connection, establish a connection between client and server.
3. Get the IP address to be converted into a MAC address.
4. Send this IP address to the server.
5. Server returns the MAC address to the client.

### Server:

1. Start the program.
2. Accept the socket which is created by the client.
3. Server maintains a table in which IP addresses and corresponding MAC addresses are stored.
4. Read the IP address which is sent by the client.
5. Map the IP address with its MAC address and return the MAC address to the client.

## PROGRAM – ARP

### CLIENT

```python
import socket

s = socket.socket()
s.connect(('localhost', 12345))

ip = input("Enter IP Address: ")

s.send(ip.encode())

mac = s.recv(1024).decode()

print("MAC Address:", mac)

s.close()
```

### SERVER

```python
import socket

s = socket.socket()
s.bind(('localhost', 12345))
s.listen(1)

print("ARP Server waiting for client...")

c, addr = s.accept()

arp_table = {
    "192.168.1.1": "AA:BB:CC:DD:EE:01",
    "192.168.1.2": "AA:BB:CC:DD:EE:02",
    "192.168.1.3": "AA:BB:CC:DD:EE:03"
}

ip = c.recv(1024).decode()

mac = arp_table.get(ip, "MAC Address not found")

c.send(mac.encode())

print("IP Address:", ip)
print("MAC Address:", mac)

c.close()
s.close()
```
# PROGRAM – RARP

### CLIENT

```python
import socket

s = socket.socket()
s.connect(('localhost', 12346))

mac = input("Enter MAC Address: ")

s.send(mac.encode())

ip = s.recv(1024).decode()

print("IP Address:", ip)

s.close()
```

### SERVER

```python
import socket

s = socket.socket()
s.bind(('localhost', 12346))
s.listen(1)

print("RARP Server waiting for client...")

c, addr = s.accept()

rarp_table = {
    "AA:BB:CC:DD:EE:01": "192.168.1.1",
    "AA:BB:CC:DD:EE:02": "192.168.1.2",
    "AA:BB:CC:DD:EE:03": "192.168.1.3"
}

mac = c.recv(1024).decode()

ip = rarp_table.get(mac, "IP Address not found")

c.send(ip.encode())

print("MAC Address:", mac)
print("IP Address:", ip)

c.close()
s.close()
```

## OUTPUT 
![alt text](<Screenshot 2026-12-02 101113.png>)

### Server Output
![alt text](<Screenshot 2026-12-02 101136.png>)

### Client Output
![alt text](<Screenshot 2026-12-02 101145.png>)

## RESULT

Thus, the Python program for simulating ARP/RARP protocols using TCP was successfully executed and the corresponding IP and MAC addresses were successfully mapped.
