# MESH

**A secure cross-device distributed file management system.**

MESH is an application-level distributed file management project designed to let users securely access, browse, and transfer files across their own registered devices, even when those devices are connected to different networks.

Instead of requiring every file to be uploaded to centralized cloud storage, MESH aims to make files accessible directly from the devices where they already reside.

> **Status:** Early development — requirements and architecture planning. Features described below are planned and are not yet available as a working release.

## Overview

Modern workflows often span desktops, laptops, and smartphones. Accessing a file on another device can require manual transfers, separate remote-access tools, or uploading data to cloud storage.

MESH aims to simplify this through one managed ecosystem of paired devices, supporting secure remote file operations, selective offline access, and direct transfers.

### Key Features (Planned)

- **Device pairing and management** — Register trusted devices, view their availability, and revoke access when necessary.
- **Remote file browsing** — Explore permitted directories and file metadata from another device.
- **Secure file access** — Read and download files with authenticated, encrypted communication.
- **Device-to-device transfers** — Initiate a transfer between two devices from a third device, without routing file contents through the controller.
- **Granular permissions** — Control permitted read, write, modify, and delete operations.
- **Selective offline access** — Pin chosen files or folders to a configurable local cache.
- **Reliable transfers** — Monitor progress, recover from interruptions, and verify file integrity.

## How It Is Intended to Work

For example, a phone can coordinate the transfer of a file from a home desktop to a laptop:

```text
                Phone
          (transfer controller)
             /         \
      commands         commands
           /             \
      Home PC  -------->  Laptop
      (source)   file     (destination)
                transfer
```

The phone issues instructions but does **not** act as an intermediary for the file contents. Authorized source and destination devices handle the data transfer.

## Proposed Technology Stack

The stack is subject to feasibility testing and architectural decisions.

| Component | Technology under consideration |
| --- | --- |
| Device agent / core services | Go (primary), Rust (alternative) |
| Android client | Kotlin |
| Optional management interface | React / Next.js |
| Local data storage | SQLite |
| Communication | QUIC / HTTP-based protocols |
| Peer connectivity | WireGuard / Tailscale or libp2p |
| Development and collaboration | Git, GitHub; Linux and Windows |

## Project Scope

The initial prototype prioritizes desktop agents and an Android client, with secure cross-network file access and transfer orchestration.

Full-device automatic synchronization, OS-level filesystem mounting, offline collaborative editing, and universal operating-system support are **outside the initial scope**.

## Development Roadmap

- [ ] Requirements baseline and feasibility study
- [ ] Architecture, security model, and networking proof of concept
- [ ] Desktop device agent and device pairing
- [ ] Remote directory browsing and file access
- [ ] Secure direct transfers and third-device coordination
- [ ] Android client and transfer monitoring
- [ ] Selective offline caching and permissions
- [ ] Integration testing, validation, and documentation

## Academic Context

MESH is being developed as a **6th-semester B.Tech Computer Science and Engineering project** at **CHARUSAT**, for the **2026–27 even semester**, under the **Cloud Computing** domain.

**Project team:**

- **Swayam Patel** — Team Lead ([Sp2736](https://github.com/Sp2736))
- **Jalisa Malik** — Team Member ([jalisa2106](https://github.com/jalisa2106))

## License

This project is licensed under the [MIT License](LICENSE).

---

*Building a more accessible, secure, and device-independent way to manage personal files.*
