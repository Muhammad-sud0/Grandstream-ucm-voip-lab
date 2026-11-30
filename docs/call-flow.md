# Call Flow and Test Scenarios

## 1. Softphone Registration

```mermaid
sequenceDiagram
    participant W as Grandstream Wave
    participant P as Grandstream UCM
    W->>P: SIP registration using configured extension
    P-->>W: Registration response
```

This is a conceptual registration flow. The exact SIP messages and transport settings depend on the lab configuration.

## 2. Internal Call

```mermaid
flowchart LR
    A["Grandstream Wave<br/>Calling extension"] --> B["Grandstream UCM<br/>Call control"]
    B --> C["Configured destination extension"]
    C --> D["Grandstream Wave<br/>Receiving endpoint"]
```

The lab was used to test calls between endpoints using Grandstream Wave. If only one endpoint/device was used at a time, adjust this diagram and description to match the actual test.

## 3. IVR Call Handling

```mermaid
flowchart TD
    A["Incoming test call"] --> B["Grandstream UCM"]
    B --> C["Configured IVR"]
    C --> D["Caller selection / configured option"]
    D --> E["Configured destination"]
```

The IVR routes calls according to the options and destinations configured in the UCM. Add the actual menu options only if you want to disclose them.

## 4. Features Tested

Record only tests that were completed successfully:

| Feature | Result / Notes |
|---|---|
| SIP extension setup | Add your verified result |
| Grandstream Wave registration | Add your verified result |
| Voice calling | Add your verified result |
| IVR call flow | Add your verified result |
| Cloud integration | Specify the exact feature tested |
| Chat | Add your verified result |
| Video calling | Add your verified result |
| Screen sharing | Add your verified result |

## 5. Troubleshooting Notes

Use this section to record issues you encountered and how you resolved them. Do not add generic fixes as though they were performed in this lab.
