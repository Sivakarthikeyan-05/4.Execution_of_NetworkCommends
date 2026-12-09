# Experiment 4: Execution of Network Commands

**NAME:** Sivakarthikeyan V  
**REGISTER NUMBER:** 212225220098  
**DEPARTMENT:** B.Tech IT 


## AIM
To execute and understand network commands in a real-time environment.

## SOFTWARE REQUIREMENTS
- Command Prompt
- Python
- Network Protocol Analyzer (Wireshark)

## PROCEDURE
To perform this experiment, follow these steps:

1. Understand basic networking commands such as `tcpdump`, `netstat`, `ifconfig`, `nslookup`, and `traceroute`.
2. Capture Ping and Traceroute PDUs using a network protocol analyzer.
3. Learn network configuration commands.
4. Understand how to switch between privileged mode and normal mode.
5. Configure router interfaces using appropriate commands.
6. Learn how to save router configurations into flash memory or permanent memory.

### Commands Covered
- Configuring the Router Commands
- General Commands to Configure Network
- Privileged Mode Commands of a Router
- Router Processes and Statistics
- IP Commands
- Other IP Commands such as `show ip route`

## PROGRAM

### Server.py

```python
import socket
import subprocess
import re

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Connected to:", addr)

while True:
    hostname = c.recv(1024).decode()

    if not hostname:
        break

    if hostname.lower() == "exit":
        break

    result = subprocess.run(
        ["ping", "-n", "4", hostname],
        capture_output=True,
        text=True
    )

    match = re.search(
        r"Minimum\s*=\s*(\d+)ms.*Maximum\s*=\s*(\d+)ms.*Average\s*=\s*(\d+)ms",
        result.stdout
    )

    if match:
        min_time, max_time, avg_time = match.groups()
        response = (
            f"Minimum: {min_time} ms\n"
            f"Average: {avg_time} ms\n"
            f"Maximum: {max_time} ms"
        )
    else:
        response = "Host Not Found or Ping Failed"

    c.send(response.encode())

c.close()
s.close()
```

### Client.py

```python
import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    ip = input("Enter the website you want to ping: ")

    if ip.lower() == 'exit':
        break

    s.send(ip.encode())

    result = s.recv(4096).decode()
    print("\nPing Statistics:")
    print(result)

s.close()
```

## OUTPUT

**Server Output:** Server waits for a client connection and executes the ping command.

**Client Output:** Enter a website name or IP address to view the ping statistics, including minimum, average, and maximum response times.

**Output Screenshot:** 

<img width="1917" height="1022" alt="image" src="https://github.com/user-attachments/assets/aba615a8-77aa-4a28-b1f1-a6e03cf94b1c" />

## RESULT

Thus, the execution of network commands was performed successfully, and ping statistics were obtained using Python client-server socket programming.
