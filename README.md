# Grandstream UCM Virtual PBX & VoIP Lab

A hands-on lab documenting the deployment and testing of a virtual Grandstream UCM PBX in VMware, with Grandstream Wave used as a softphone endpoint.

> **Scope note:** This is a lab project, not a production deployment. A physical IP phone was not used; Grandstream Wave was used to perform endpoint tests. Only describe cloud features and other functions that you personally configured and verified.

## Objectives

- Deploy Grandstream UCM as a virtual machine in VMware.
- Create SIP extensions and test endpoint registration.
- Use Grandstream Wave as a softphone.
- Configure and test an IVR call flow.
- Explore the Grandstream cloud integration options used in this lab.
- Test available Unified Communications features, including voice calls, chat, video calls, and screen sharing.

## Lab Components

| Component | Role |
|---|---|
| Grandstream UCM | Virtual PBX / call control |
| VMware | Virtualization platform hosting the UCM |
| Grandstream Wave | Softphone used as the SIP endpoint |
| SIP extensions | Internal identities used for endpoint testing |
| IVR | Automated call handling and routing |

## Implementation Summary

1. Installed and started the Grandstream UCM software in a VMware virtual machine.
2. Completed the initial PBX configuration.
3. Created SIP extensions.
4. Configured Grandstream Wave and used it to test extension registration and calls.
5. Configured and tested an IVR flow.
6. Explored the cloud integration functionality available in the lab.
7. Tested the communication features available in the configured environment, including voice, chat, video, and screen sharing.

## Architecture

See [Lab Architecture](docs/lab-architecture.md) and [Call Flow](docs/call-flow.md).

```mermaid
flowchart TD
    VM[VMware Virtual Machine] --> UCM[Grandstream UCM Virtual PBX]
    UCM --> SIP[SIP Extensions]
    SIP --> W1[Grandstream Wave Softphone]
    SIP --> W2[Additional Wave Endpoint, if configured]
    UCM --> IVR[IVR / Call Routing]
    UCM -.-> CLOUD[Grandstream Cloud Integration]
```

The diagram is a logical overview. It does not represent exact network paths, protocols beyond the tested SIP endpoint use, or a production topology.

## Validation / Test Checklist

- [ ] UCM administration interface accessible
- [ ] SIP extension created
- [ ] Grandstream Wave registered successfully
- [ ] Internal voice call completed
- [ ] IVR answered and routed a test call as configured
- [ ] Cloud integration tested (document the exact feature used)
- [ ] Chat tested
- [ ] Video call tested
- [ ] Screen sharing tested
- [ ] Screenshots reviewed and sanitized before publication

Only check items that you personally verified.

## Screenshots

Add your own sanitized screenshots to the [`screenshots/`](screenshots/) directory. Suggested evidence:

- UCM dashboard
- SIP extension configuration (hide credentials)
- IVR configuration
- Grandstream Wave registration / call screen
- Successful test call
- Cloud integration page, if safe to share

The repository currently includes a placeholder README in that directory; it does not contain fabricated screenshots.

## Security and Privacy

Before publishing, remove or blur:

- SIP passwords, authentication IDs, QR codes, and provisioning links
- Cloud account details, tokens, and email addresses
- Public IP addresses, sensitive hostnames, and private contact information
- Any customer, employer, or third-party information

Do not upload the UCM ISO, licensed software, firmware, configuration backups, or proprietary files unless you have permission and the applicable redistribution rights.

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
    └── README.md
```

## Author

**Muhammad Amr**  
IT Infrastructure Engineer | System Administrator

## Disclaimer

This repository documents a personal learning lab. Product names are used only to identify the technologies involved. This project is not affiliated with or endorsed by Grandstream.
