# Sentinel Stack

### Historical Systems-Security Research and Integration Experiments

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Systems%20Security-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Research-eBPF%20%2F%20Virtualization-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-RISC--V%20%2F%20ARM64-00b894?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Frozen-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

> **Project Status: FROZEN — December 2026**
>
> Sentinel Stack is preserved as a historical systems-security research and integration repository. Active development of this umbrella project has been paused as the research focus moves toward Linux kernel security and operating-system security.
>
> This repository contains multiple related but independently developed experiments. It does not represent a completed, production-ready, or fully validated unified security platform.
>
> Individual component repositories remain available independently. Freezing or archiving this repository does not archive those separate repositories.

---

## Overview

Sentinel Stack is an experimental systems-security project that explored how security policies, process execution, information-flow tracking, network controls, virtualization, and hardware-assisted enforcement could be studied across different layers of a computing system.

The original architectural direction investigated a relationship between high-level program intent and lower-level enforcement mechanisms.

The research covered several complementary areas:

- **Compiler and policy research:** expressing security-related intent and exploring information-flow control through a custom language and compiler infrastructure.
- **Linux runtime enforcement:** experimenting with eBPF, Linux Security Module hooks, process tracking, and taint-related policy enforcement.
- **Network enforcement:** exploring XDP and AF_XDP-based packet processing and network isolation.
- **Virtual-machine introspection:** investigating how a hypervisor can inspect and protect selected guest-kernel state.
- **Hardware-assisted security:** exploring architectural information-flow control and custom RISC-V exception semantics.
- **Firmware and privilege separation:** experimenting with ARM64 bare-metal execution and x86 System Management Mode.

These research tracks share a broader security motivation, but they have different implementations, architectures, assumptions, and validation levels.

**The original goal was cross-layer integration. The repository should not be interpreted as evidence that all these layers currently form one functioning enforcement pipeline.**

---

## Research Areas and Components

The repository preserves the following components and experiments.

| Component | Location | Research area |
|---|---|---|
| Telos Lang | [`telos-lang/`](https://github.com/nevinshine/telos-lang) | Policy-oriented language, compiler infrastructure, IFC and Z3 experiments |
| Telos Runtime | [`legacy_v1/telos-runtime/`](https://github.com/nevinshine/telos-runtime) | Python control plane, Go loader and eBPF LSM runtime experiments |
| Hyperion XDP | [`hyperion-xdp/`](https://github.com/nevinshine/hyperion-xdp) | XDP, AF_XDP and network dataplane experiments |
| Sentinel VMI | [`sentinel-vmi/`](https://github.com/nevinshine/sentinel-vmi) | KVM-backed virtual-machine introspection and memory protection research |
| TCA Silicon | [`tca-silicon/`](https://github.com/nevinshine/tca-silicon) | RISC-V architectural taint and information-flow-control experiments |
| TCA Prototype | [`tca-prototype/`](tca-prototype/) | Bare-metal test programs and early TCA experimentation |
| Sentinel ARM64 | [`sentinel-arm64/`](sentinel-arm64/) | ARM64 bare-metal hypervisor prototype |
| Sentinel SMM | [`sentinel-smm/`](sentinel-smm/) | UEFI and System Management Mode experiments |
| Sentinel-CC | [`legacy_v1/sentinel-cc/`](legacy_v1/sentinel-cc/) | Earlier compiler and syscall-instrumentation research |

The component repositories and directories are not interchangeable. In particular, Sentinel VMI, Sentinel ARM64, Sentinel SMM, and TCA Silicon represent distinct research efforts rather than different names for one hypervisor implementation.

### 1. Compiler and Policy Research

The [Telos Lang](https://github.com/nevinshine/telos-lang) project explores how security-related declarations and information-flow constraints could be represented in a custom language.

Its research areas include:

- Custom language parsing and semantic analysis.
- Security labels and information-flow checking.
- Z3-backed constraint checking.
- LLVM-based code-generation experiments.
- Experimental BPF, XDP, and RISC-V code-generation paths.

The current compiler has important implementation boundaries. Its checks cover a limited set of supported language constructs and do not constitute a general proof of program correctness, complete non-interference, or production enforcement.

See the [Telos Lang repository](https://github.com/nevinshine/telos-lang) for its implementation status and limitations.

### 2. Linux Runtime Security

The [Telos Runtime](https://github.com/nevinshine/telos-runtime) project explores runtime security for autonomous workloads.

Its implementation work includes:

- A Python-based control plane called Cortex.
- A Go-based eBPF loader and daemon.
- C-based eBPF programs.
- Selected Linux Security Module hooks.
- Process registration and taint-state management.
- Execution, file-access, and network-policy experiments.
- Audit events and runtime telemetry.

The repository also contains experiments involving process creation, selected IPC mechanisms, DNS interception, and optional communication with other projects.

These mechanisms mediate selected kernel operations. They do not establish complete mediation of every process, file access, or network transmission, and their validation should be considered separately from the other Sentinel Stack components.

### 3. Network Dataplane Research

[Hyperion XDP](https://github.com/nevinshine/hyperion-xdp) explores high-performance network filtering and packet-processing mechanisms using eBPF/XDP and AF_XDP.

Its research areas include:

- XDP packet filtering and redirection.
- eBPF map-based policy decisions.
- Go-based AF_XDP userspace processing.
- Queue lifecycle and descriptor ownership.
- Network telemetry and performance experiments.

The project also investigates failure behaviour in AF_XDP zero-copy queue management on specific hardware and driver configurations.

The Hyperion repository should be treated as an independent network-security research project. Its presence here does not prove that every network policy generated by another component is automatically enforced by Hyperion.

### 4. Virtual-Machine Introspection

[Sentinel VMI](https://github.com/nevinshine/sentinel-vmi) explores hypervisor-assisted introspection and protection of guest operating systems.

Its research includes:

- KVM-backed virtual-machine introspection.
- Guest memory access and address translation.
- Kernel structure and process-state inspection.
- Nested page-table protection experiments.
- Cross-component signalling interfaces.

The project investigates hardware-assisted isolation of selected guest state from the guest operating system.

It remains an experimental virtualization-security project. Its assumptions about the host, hypervisor, processor features, and guest environment are specific to its implementation.

**Architecture clarification:** Sentinel VMI is a separate KVM-based VMI project. It should not be described as the RISC-V Machine-Mode hypervisor in the original Sentinel Stack architecture diagram.

### 5. Teleological Capability Architecture (TCA)

[TCA Silicon](https://github.com/nevinshine/tca-silicon) explores architectural information-flow control and hardware-assisted security enforcement on a RISC-V-based design.

The research investigates:

- Architectural taint propagation.
- Hardware-assisted information-flow-control concepts.
- Custom exception and trap semantics.
- Integration points between software policy and processor behaviour.

The current documented validation demonstrates:

- Simulated QEMU exception semantics.
- Architectural taint-propagation behaviour.
- Custom trap routing.

The project does **not** currently establish:

- Synthesized hardware security guarantees.
- Physical timing validation.
- Side-channel resistance.
- FPGA validation.
- ASIC implementation or validation.

The separate `tca-prototype/` directory preserves earlier bare-metal tests and related experimentation. Its documentation includes historical assumptions and build references that may not match the current repository layout.

### 6. Firmware and Bare-Metal Experiments

The repository also preserves two distinct low-level security experiments.

**Sentinel ARM64**

The `sentinel-arm64/` directory contains an ARM64 bare-metal hypervisor prototype, including boot code, exception handling, memory-management code, and recorded QEMU execution outputs.

**Sentinel SMM**

The `sentinel-smm/` directory contains an x86 firmware and System Management Mode research prototype, including EDK2-related source, SMI handling experiments, and Intel MEI-related components.

These projects explore different privilege and firmware boundaries. Their presence does not establish a complete, hardware-validated root of trust or resistance to compromised firmware.

---

## Architectural Direction

The original Sentinel Stack concept explored how security information could move between compiler-level analysis, operating-system enforcement, and hardware-assisted mechanisms.

The following diagram represents that research direction, not a verified end-to-end implementation.

```mermaid
flowchart TD
    A["Program and Security Policy"]
    B["Compiler and Policy Research<br/>Telos Lang / Z3 / IFC"]

    C["Linux Runtime Experiments<br/>Telos Runtime / eBPF / LSM"]
    D["Network Dataplane Experiments<br/>Hyperion / XDP / AF_XDP"]

    E["Virtualization Research<br/>Sentinel VMI"]
    F["Hardware Architecture Research<br/>TCA Silicon"]
    G["Firmware and Bare-Metal Research<br/>Sentinel ARM64 / SMM"]

    A --> B
    B -. "Explored integration" .-> C
    B -. "Explored integration" .-> F

    C -. "Optional interfaces" .-> D
    C -. "Experimental interfaces" .-> E

    E -. "Research relationship" .-> G
    F -. "Separate hardware experiments" .-> G
```

The dashed connections indicate architectural relationships that were explored or represented through interfaces and experiments. They should not be interpreted as proof that every component is currently connected, deployed, or validated together.

---

## Validation and Evidence

The repository preserves source code, test programs, logs, diagrams, benchmark harnesses, and recorded outputs from different stages of development.

Relevant locations include:

| Location | Contents |
|---|---|
| `tests/integration/` | Integration tests, benchmark programs, and recorded output |
| `tests/benchmarks/` | Benchmark harnesses and historical CSV/SVG results |
| `tests/red_team/` | Security testing and demonstration programs |
| `tca-prototype/` | Bare-metal test source and recorded outputs |
| `sentinel-arm64/` | ARM64 build and QEMU execution artifacts |
| `docs/artifacts/` | Preserved verifier and map-related artifacts |
| `logs/` | Historical audit logs |
| `release_payload/` | Previously packaged binaries and source snapshots |

The existence of a test, benchmark, binary, or log does not by itself establish that the corresponding component works in every environment or that the entire stack has passed an end-to-end security evaluation.

### Performance results

Historical performance and stress-testing artifacts are retained in the repository.

They belong to different experiments and environments, including Linux/eBPF runtime testing and hardware-simulation work. They should not be combined into a single performance comparison without a common methodology and reproducible test conditions.

The earlier headline comparison between a simulated TCA datapath and a simulated eBPF hook is therefore not presented here as an established performance result.

A reproducible performance claim should document at least:

- Hardware and processor configuration.
- Kernel and toolchain versions.
- Exact component revisions.
- Workload and measurement procedure.
- Baseline and instrumented measurements.
- Repeated runs and statistical variation.
- Raw results and the scripts used to generate them.

### Validation boundary

No single test suite in this repository establishes that the compiler, Linux runtime, XDP dataplane, hypervisor, and hardware experiments together provide a complete security boundary.

Each component must be evaluated against its own implementation and validation records.

---

## Threat Model and Security Limitations

Sentinel Stack does not have one fully implemented or independently validated threat model covering every component.

The individual projects make different assumptions about their execution environments, including:

- Trust in the host kernel or hypervisor.
- Correctness of compiler and policy-analysis logic.
- Availability of required processor features.
- Correct loading and attachment of eBPF programs.
- Correctness of guest-memory interpretation and virtualization configuration.
- Correctness of the simulated or modified processor implementation.

The repository should not be interpreted as providing protection against arbitrary compromise of the complete host, firmware, hypervisor, or hardware platform.

The combined project does not establish protection against:

- All privileged-kernel or host-level attackers.
- Hypervisor compromise or VM escape.
- Hardware and microarchitectural side channels.
- Arbitrary DMA-capable adversaries.
- Physical fault injection.
- Malicious or compromised compiler toolchains.
- Every possible process, filesystem, or network bypass.

The individual components have additional limitations documented in their respective repositories.

**Sentinel Stack is a research archive, not a production endpoint-security product, a replacement for operating-system hardening, or a formally verified security platform.**

---

## Repository Setup and Reproducibility

The repository contains multiple submodules and historical build artifacts.

Clone the repository and initialize the submodules declared in the root `.gitmodules` file:

```bash
git clone --recurse-submodules https://github.com/nevinshine/sentinel-stack.git
cd sentinel-stack
```

Inspect the recorded submodule revisions:

```bash
git submodule status --recursive
```

Some nested gitlink entries in the historical `tca-prototype/` workspace are not declared in the root `.gitmodules` file. A recursive clone may therefore not reproduce every historical development environment.

### Build status

There is currently **no supported single-command build for the complete Sentinel Stack**.

The root `Makefile` is a historical integration build script and contains path assumptions that no longer match the repository layout:

- It expects `telos-runtime/` at the repository root, whereas the declared submodule is located at `legacy_v1/telos-runtime/`.
- It expects `sentinel-cc/` at the repository root, whereas the preserved source is located at `legacy_v1/sentinel-cc/`.
- Its aggregate build and release targets depend on these paths.

The previously documented `make demo` command is not a target in the root Makefile.

The `tca-prototype/README.md` also contains historical build instructions that refer to paths and build files not present in the current root layout.

For these reasons, no full-stack build or execution command is advertised here. Individual components should be inspected and built using their own repositories and current component-level documentation.

### Deployment caution

The repository retains historical Kubernetes, Ansible, Vagrant, and telemetry configuration.

These files are research and lab scaffolding, not a production deployment package.

In particular, the Kubernetes DaemonSet manifest currently includes privileged containers and a literal development authentication token. **Do not apply the manifest to a real cluster as-is.** Review and replace its security configuration before any isolated testing.

The contents of `release_payload/` are preserved artifacts and source snapshots. They are not guaranteed to be current, reproducible, or suitable for deployment.

---

## Repository Structure

The following is a representative view of the repository layout:

```text
sentinel-stack/
├── .gitmodules
├── Makefile
├── README.md
├── docs/
│   ├── architecture.svg
│   ├── network_flow.svg
│   ├── sentinel_whitepaper.md
│   ├── tca_execution_ring.md
│   └── artifacts/
├── telos-lang/                 # Telos Lang submodule
├── hyperion-xdp/               # Hyperion XDP submodule
├── sentinel-vmi/               # Sentinel VMI submodule
├── tca-silicon/                # TCA Silicon submodule
├── tca-prototype/              # Earlier TCA experiments
├── legacy_v1/
│   ├── telos-runtime/          # Telos Runtime submodule
│   └── sentinel-cc/            # Earlier compiler/instrumentation source
├── sentinel-arm64/             # ARM64 bare-metal experiments
├── sentinel-smm/               # UEFI/SMM experiments
├── tests/
│   ├── integration/
│   ├── benchmarks/
│   └── red_team/
├── release_payload/            # Historical packaged artifacts
├── ansible/                    # Deployment experiments
├── k8s/                        # Kubernetes lab manifest
├── telemetry/                  # Prometheus/Grafana configuration
├── logs/
└── Vagrantfile
```

This is a historical umbrella repository. For the implementation details of a particular component, consult its own source tree and documentation.

---

## Related Projects

The following repositories preserve the individual research efforts:

- [Telos Lang](https://github.com/nevinshine/telos-lang)
- [Telos Runtime](https://github.com/nevinshine/telos-runtime)
- [Hyperion XDP](https://github.com/nevinshine/hyperion-xdp)
- [Sentinel VMI](https://github.com/nevinshine/sentinel-vmi)
- [TCA Silicon](https://github.com/nevinshine/tca-silicon)

Their development status and licenses are maintained independently of this repository.

---

## License

The root Sentinel Stack repository is licensed under the MIT License. See [`LICENSE`](LICENSE).

Some components and submodules have their own licenses. The root license should not be assumed to replace or override the license of independently maintained component repositories. Consult the applicable component license before redistributing or reusing its code.
