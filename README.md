# Grandstream UCM Virtual PBX & VoIP Lab

A hands-on VoIP lab documenting the deployment, configuration, and testing of a virtual Grandstream UCM PBX in VMware, using Grandstream Wave as a softphone endpoint.

## Project Overview

This project explores the core concepts of IP telephony and Unified Communications through a virtual PBX lab.

Grandstream UCM was deployed in a VMware virtual machine, SIP extensions were configured, and Grandstream Wave was used as a softphone to test communication between endpoints.

A physical IP phone was not used in this lab.

## Objectives

- Deploy Grandstream UCM in a VMware virtual machine.
- Configure SIP extensions and test endpoint registration.
- Use Grandstream Wave as a softphone.
- Configure and test an IVR call flow.
- Explore Grandstream cloud integration.
- Test Unified Communications features available in the lab environment.

## Lab Components

| Component | Role |
|---|---|
| Grandstream UCM | Virtual PBX and call control |
| VMware | Virtualization platform hosting UCM |
| Grandstream Wave | Softphone endpoint |
| SIP Extensions | Internal extension identities |
| IVR | Automated call handling and routing |

## Implementation Summary

1. Installed and started Grandstream UCM in a VMware virtual machine.
2. Completed the initial PBX configuration.
3. Created SIP extensions.
4. Configured Grandstream Wave as a softphone.
5. Tested SIP registration and internal voice calls.
6. Configured and tested an IVR call flow.
7. Explored Grandstream cloud integration.
8. Tested communication features including voice calls, chat, video calls, screen sharing, and call recording.

## Lab Architecture

The lab uses a virtualized PBX with SIP extensions and softphone endpoints.

```mermaid
flowchart TD
    VM[VMware Virtual Machine] --> UCM[Grandstream UCM Virtual PBX]
    UCM --> SIP[SIP Extensions]
    SIP --> W1[Grandstream Wave Softphone]
    SIP --> W2[Additional Wave Endpoint]
    UCM --> IVR[IVR / Call Routing]
    UCM -.-> CLOUD[Cloud Integration]
```

This diagram represents the logical lab setup and does not describe a production network topology.

## Validation and Testing

The following features were tested in the lab:

- UCM administration interface
- SIP extension configuration
- Grandstream Wave endpoint registration
- Internal voice calls
- IVR call handling and routing
- Grandstream cloud integration options
- Chat
- Video calls
- Screen sharing
- Call recording

## Project Screenshots

The following screenshots document the lab configuration and testing.

### Screenshot 1
![Screenshot 1](screenshots/1.jpeg)

### Screenshot 2
![Screenshot 2](screenshots/2.jpeg)

### Screenshot 3
![Screenshot 3](screenshots/3.jpeg)

### Screenshot 4
![Screenshot 4](screenshots/4.jpeg)

### Screenshot 5
![Screenshot 5](screenshots/5.jpeg)

### Screenshot 6
![Screenshot 6](screenshots/6.jpeg)

### Screenshot 7
![Screenshot 7](screenshots/7.jpeg)

### Screenshot 8
![Screenshot 8](screenshots/8.jpeg)

### Screenshot 9
![Screenshot 9](screenshots/9.jpeg)

### Screenshot 10
![Screenshot 10](screenshots/10.jpeg)

### Screenshot 11
![Screenshot 11](screenshots/11.jpeg)

### Screenshot 12
![Screenshot 12](screenshots/12.jpeg)

### Screenshot 13
![Screenshot 13](screenshots/13.jpeg)

### Screenshot 14
![Screenshot 14](screenshots/14.jpeg)

### Screenshot 15
![Screenshot 15](screenshots/15.jpeg)

### Screenshot 16
![Screenshot 16](screenshots/16.jpeg)

### Screenshot 17
![Screenshot 17](screenshots/17.jpeg)

### Screenshot 18
![Screenshot 18](screenshots/18.jpeg)

## Documentation

- [Lab Architecture](docs/lab-architecture.md)
- [Call Flow](docs/call-flow.md)

## Security and Privacy

Sensitive information should not be shared publicly. Before publishing screenshots, ensure that they do not expose:

- SIP passwords or authentication credentials
- QR codes, provisioning links, or access tokens
- Cloud account details or personal email addresses
- Public IP addresses or sensitive hostnames
- Employer, customer, or third-party confidential information

Do not upload licensed ISO files, firmware, configuration backups, or proprietary software unless redistribution is permitted.

## Repository Structure

```text
grandstream-ucm-voip-lab/
├── README.md
├── .gitignore
├── LICENSE
├── docs/
│   ├── lab-architecture.md
│   └── call-flow.md
└── screenshots/
    ├── 1.jpeg
    ├── 2.jpeg
    ├── 3.jpeg
    └── ... 18 screenshots
```

## Author

**Muhammad Amr**  
IT Infrastructure Engineer | System Administrator

## Disclaimer

This repository documents a personal learning lab. Product names are used only to identify the technologies involved. This project is not affiliated with or endorsed by Grandstream.
