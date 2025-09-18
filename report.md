# Port Scanner Project Report

## Introduction
This project implements a simple port scanner, a fundamental tool in cybersecurity. It checks whether specific ports on a target host are open or closed.

## Objective
To understand how network communication works at the port level and how attackers use port scanning during the reconnaissance phase of an attack.

## How It Works
- The script uses Python's `socket` library.
- It attempts to connect to a list of common ports on a target host.
- If the connection succeeds, the port is open. If it fails, the port is closed.

## Use Cases
- Network administrators can detect unnecessary open ports.
- Security analysts use port scans to map the attack surface.

## Ethical Considerations
- Only scan hosts you own or are authorized to test.
- Unauthorized scanning may violate laws or terms of service.

## Advantages
- Lightweight and simple
- Requires no external libraries
- Educational — shows TCP connection basics

## Limitations
- Scans only predefined common ports
- No service detection
- Slower than advanced tools like Nmap

## Future Improvements
- Add threaded scanning to improve speed
- Implement full port range scanning
- Include service detection via banner grabbing
