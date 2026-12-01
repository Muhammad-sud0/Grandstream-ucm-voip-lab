# Lab Architecture

## Purpose

This document describes the logical architecture of the Grandstream UCM lab deployed in VMware.

## Components

### VMware

Hosts the virtual machine running the Grandstream UCM software.

### Grandstream UCM

Acts as the central PBX for the lab. The configured functions included SIP extensions and IVR/call handling.

### Grandstream Wave

Used as a software-based phone (softphone) to test endpoint registration and communication. No physical IP phone was used in this lab.

### Cloud integration

The UCM environment was connected with Grandstream cloud functionality. The exact cloud feature and connection method should be documented here only to the level actually configured and tested.

## Logical Diagram

```mermaid
flowchart TB
    subgraph HOST["Virtualization Host"]
        VM["VMware"]
        UCM["Grandstream UCM Virtual Machine"]
        VM --> UCM
    end

    UCM --> EXT["Configured SIP Extension(s)"]
    EXT --> WAVE["Grandstream Wave Softphone"]
    UCM --> IVR["Configured IVR"]
    UCM -.-> CLOUD["Grandstream Cloud Service"]
```



## Endpoint Testing

Grandstream Wave was used in place of a physical IP phone. It provided a software endpoint for testing the configured extension(s) and call behavior.
