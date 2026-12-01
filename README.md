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

| Component        | Role                                |
| ---------------- | ----------------------------------- |
| Grandstream UCM  | Virtual PBX and call control        |
| VMware           | Virtualization platform hosting UCM |
| Grandstream Wave | Softphone endpoint                  |
| SIP Extensions   | Internal extension identities       |
| IVR              | Automated call handling and routing |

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

### Main Lab Overview

\<p align="center">
&#x20; \<img src="screenshots/1.jpeg" width="850" alt="Grandstream UCM Main Lab Overview">
\</p>

### Configuration and Testing

\<table>   \<tr>     \<td align="center">\<img src="screenshots/2.jpeg" width="250" alt="Screenshot 2">\</td>     \<td align="center">\<img src="screenshots/3.jpeg" width="250" alt="Screenshot 3">\</td>     \<td align="center">\<img src="screenshots/4.jpeg" width="250" alt="Screenshot 4">\</td>   \</tr>   \<tr>     \<td align="center">\<img src="screenshots/5.jpeg" width="250" alt="Screenshot 5">\</td>     \<td align="center">\<img src="screenshots/6.jpeg" width="250" alt="Screenshot 6">\</td>     \<td align="center">\<img src="screenshots/7.jpeg" width="250" alt="Screenshot 7">\</td>   \</tr>   \<tr>     \<td align="center">\<img src="screenshots/8.jpeg" width="250" alt="Screenshot 8">\</td>     \<td align="center">\<img src="screenshots/9.jpeg" width="250" alt="Screenshot 9">\</td>     \<td align="center">\<img src="screenshots/10.jpeg" width="250" alt="Screenshot 10">\</td>   \</tr>   \<tr>     \<td align="center">\<img src="screenshots/11.jpeg" width="250" alt="Screenshot 11">\</td>     \<td align="center">\<img src="screenshots/12.jpeg" width="250" alt="Screenshot 12">\</td>     \<td align="center">\<img src="screenshots/13.jpeg" width="250" alt="Screenshot 13">\</td>   \</tr>   \<tr>     \<td align="center">\<img src="screenshots/14.jpeg" width="250" alt="Screenshot 14">\</td>     \<td align="center">\<img src="screenshots/15.jpeg" width="250" alt="Screenshot 15">\</td>     \<td align="center">\<img src="screenshots/16.jpeg" width="250" alt="Screenshot 16">\</td>   \</tr>   \<tr>     \<td align="center">\<img src="screenshots/17.jpeg" width="250" alt="Screenshot 17">\</td>     \<td align="center">\<img src="screenshots/18.jpeg" width="250" alt="Screenshot 18">\</td>     \<td>\</td>   \</tr> \</table>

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
