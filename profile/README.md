<p align="center">
  <img src="https://raw.githubusercontent.com/AnvayaOS/.github/main/assets/banners/anvayaos.svg" width="100%" alt="AnvayaOS: The Operating System for the Intelligence Age">
</p>

<p align="center">
  A clean-slate, capability-based operating system for RISC-V, written in Rust.
</p>

<p align="center">
  <a href="https://anvaya.dev">Website</a> ·
  <a href="https://anvaya.dev/demo">Live demo</a> ·
  <a href="https://anvaya.dev/status">Status</a> ·
  <a href="https://anvaya.dev/manifesto">Manifesto</a> ·
  <a href="https://anvaya.dev/changelog">Changelog</a>
</p>

> **Release line:** v1.9.2 (the booted desktop). On QEMU, AnvayaOS boots a window
> manager with fourteen native apps, up to `3840×2160`, on an encrypted disk that
> opens with a password. Drivers, services and the desktop start again when they
> fail, and apps run on several cores. Try it at
> [anvaya.dev/demo](https://anvaya.dev/demo). WASM desktop apps, Powerbox dialogs,
> host folders and 3D do not boot yet. The QEMU board models (`anvaya-fml13v01` and
> `shakti_c`) stay. DC-ROMA FML13V01 and SHAKTI C-class remain **Buildable**
> (QEMU-proven only; no accepted physical silicon boot yet), and a Phase-1
> external third-party security audit remains pending. The source repositories
> remain private until the first public release.

## What AnvayaOS Is

AnvayaOS gives nothing power by default. Every program, driver and AI agent can
reach only the resources it has been explicitly handed as a capability, and
every capability can be traced back to where it came from and revoked.

The kernel stays small. Drivers, storage and networking run outside it as
isolated, signed tasks; all cryptography is post-quantum by default; and AI
agents run inside audited execution contexts with a stated goal. Every release
ships with a reproducible boot log, so nothing is claimed that the log cannot
show.

```mermaid
flowchart TB
    subgraph user["User mode: isolated tasks, each with its own capabilities"]
        apps["Signed WASM apps"]
        agents["AI agents"]
        services["Services and drivers"]
    end
    nucleus["Nucleus: capabilities · memory · scheduler · IPC"]
    hw[("RISC-V: QEMU today, physical boards next")]
    apps & agents & services --> nucleus
    nucleus --> hw
```

## What Works Today

Proven under QEMU by every release's gates:

- Capability-based security with delegation, attenuation and lineage-based revocation
- Preemptive real-time scheduling with 20 ms slices and synchronous/asynchronous IPC
- Drivers (VirtIO block, net, input), storage, networking, and compositor as signed, isolated user-mode tasks (`polling=0`, `kernel_fallbacks=0`)
- Interactive desktop with an on-screen shell and capability-scoped app windows
- ML-KEM, ML-DSA and SLH-DSA verified against pinned NIST ACVP test vectors, with hybrid signatures on packages
- Twelve signed WebAssembly apps running with deny-by-default permissions
- Signed userspace Broker/AEC and isolated WASM model task, with identity, goals, quotas, protected M-mode checkpoint anchors, and a recoverable audit trail
- Finite-model capability and VirtIO-transport formal proofs (Kani, Verus, Lean 4) within published proof-domain assumptions

Checked on the running v1.9.2 desktop, outside the release gates:

- Fourteen native apps, isolated from each other: Terminal, Files, Text Editor, Notes, Calculator, Clock, Calendar, Media Player, Screenshot, Archive Tool, Settings, Task Manager, App Manager and Anvaya Web
- Display, sound, input and clipboard through signed user-mode drivers, restarted after a fault
- An encrypted disk with a password, a lock screen, and an assistant that only proposes steps

You can watch the kernel boot and interact with the desktop/shell in your browser at
[anvaya.dev/demo](https://anvaya.dev/demo).

## Roadmap

| Release | Scope | State |
| --- | --- | --- |
| 0.1 to 0.9 | First boot, capabilities, WASM apps, AI agents, constitution, post-quantum crypto, device mesh, energy broker | Released |
| 1.0 | QEMU-proven milestone | Released |
| 1.2 | Multi-core real-time scheduling and asynchronous IPC | Released |
| 1.5 | Drivers as signed user-mode tasks | Released |
| 1.6 | Content-addressed storage service | Released |
| 1.7 | Capability sockets and network service | Released |
| 1.7.2 | Audit repairs and native intelligence (25 September 2026) | Released |
| 1.8.0 | Intelligence and verification maturation (1 October 2026) | Released |
| 1.8.1 | Firmware admission, proof-build maintenance and complete local gates (6 October 2026) | Released |
| 1.8.2 | SHAKTI C-class boot readiness: third kernel target, QEMU `shakti_c` lanes, vendor kit (7 October 2026) | Released |
| 1.8.3 | Interrupt-delivery repair and restarted driver PLIC drain | Released |
| 1.8.4 | SHAKTI C-class family kit, `rv64imac` build, fault-checked DTB copy | Released |
| 1.8.5 | User-mode VirtIO input driver and interactive desktop groundwork | Released |
| 1.8.6 | QEMU board models, 1024×768 `ramfb` desktop, WASM app windows, preemptible resident services | Released |
| 1.8.8 | Hardening, lazy FPU context isolation, crash-safe native intelligence recovery and proof-harness repair (carries the v1.8.7 fixes) | Released |
| 1.9.0 | VM memory and task scale, one-command desktop launcher and keyboard repair; new desktop, device and app code as libraries that do not boot yet | Released |
| 1.9.1 | Security and soundness hardening: closes the 42 recorded v1.9.0 defects and a second audit pass; the new desktop, device and app code still does not boot | Released |
| 1.9.2 | The booted desktop: fourteen native apps on an encrypted disk, automatic restarts, apps on several cores, and a smaller kernel | **Current release** (QEMU-proven; site & demo live) |
| Later | WASM desktop apps, and physical FML13V01 / SHAKTI silicon acceptance | Physical boards pending |

Every milestone and its evidence is on the [status page](https://anvaya.dev/status).

## Repositories

Source repositories remain private while pre-public hardening completes; public
reference documentation and release evidence are served at
[anvaya.dev](https://anvaya.dev).

| Repository | What it holds | Visibility |
| --- | --- | --- |
| `anvaya` | The operating system: nucleus, services, runtime and proofs | Private |
| `rfcs` | Design proposals and architecture decisions ([public index](https://anvaya.dev/docs/rfcs)) | Private |
| `anvaya-site` | Source of [anvaya.dev](https://anvaya.dev) and live demo backend | Private |
| `anvaya-docs` | Documentation hub: guides, API references and tutorials | Private |
| `anvaya-sdk` | Developer SDK, `anvaya-ui` and guest tooling | Private |
| `anvaya-apps` | Reference apps and demos | Private |
| `anvaya-hardware` | Hardware specs and RISC-V extensions (planned) | Private |
| `anvaya-infra` | Infrastructure guides and VM runbooks (core scripts live in `anvaya`) | Private |
| [.github](https://github.com/AnvayaOS/.github) | This profile and the community files | Public |

## Get Involved

AnvayaOS welcomes Rust and systems developers, formal-verification and
security researchers, RISC-V hardware engineers, AI-systems researchers, and
technical writers.

- **Contribute:** [anvaya.dev/contribute](https://anvaya.dev/contribute), and
  read the [contributing guide](https://github.com/AnvayaOS/.github/blob/main/CONTRIBUTING.md)
  and [Code of Conduct](https://github.com/AnvayaOS/.github/blob/main/CODE_OF_CONDUCT.md).
- **Sponsor or partner:** [anvaya.dev/sponsor](https://anvaya.dev/sponsor).
- **Security:** report vulnerabilities privately, as described in the
  [security policy](https://github.com/AnvayaOS/.github/blob/main/SECURITY.md).

## License

The AnvayaOS source is private while it matures. It will be published under
either the
[Apache License, Version 2.0](https://github.com/AnvayaOS/.github/blob/main/LICENSE-APACHE)
or the [MIT License](https://github.com/AnvayaOS/.github/blob/main/LICENSE-MIT),
at your option, once it is mature enough. Release evidence is public now at
[anvaya.dev](https://anvaya.dev/status).

## Citation

```bibtex
@misc{anvayaos,
  title        = {AnvayaOS: The Operating System for the Intelligence Age},
  author       = {Alphin Tom},
  year         = {2026},
  howpublished = {\url{https://anvaya.dev}},
  note         = {Contact: info@anvaya.dev; GitHub: https://github.com/AnvayaOS}
}
```


## Current release coordination

This repository follows the **v1.9.2 release line**. The [coordination record](../RELEASE_COORDINATION.md) identifies the exact core source and acceptance requirements. Physical-board acceptance and external audit remain pending.
