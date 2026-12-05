# ☁️ OCI CloudPilot

**From capacity unavailable to cloud ready.**

A lightweight automation toolkit for provisioning Oracle Cloud instances, handling capacity errors and transforming a newly provisioned VPS into a secure, private cloud server.

Built and validated through a successful real-world Oracle Cloud deployment.

## Results

| Metric | Achievement |
|---|---|
| Successful provisioning | Attempt #110 |
| Processor | 2 ARM OCPUs |
| Memory | 12 GB RAM |
| Storage | 50 GB |
| Automated tests | 35/35 passed |
| Recorded cloud charges | $0.00 |
| Reboot recovery | Passed |

## Features

### Automated Provisioning

- Automatic retries when Oracle reports insufficient capacity.
- Configurable retry intervals with random jitter.
- Exponential backoff and API throttling protection.
- Duplicate-instance prevention.
- Persistent state and attempt history.
- Automatic termination after successful provisioning.
- Resource and cost safety checks.

### Live Dashboard

- Real-time provisioning status.
- Next retry countdown.
- Attempt history.
- Configurable retry settings.
- Start, stop and status controls.

### Secure Cloud Setup

- Ubuntu 24.04 ARM64.
- Automated security updates.
- SSH hardening and firewall protection.
- Docker and Docker Compose.
- Tailscale private networking.
- Glances server monitoring.
- Automatic service recovery after reboot.

## How It Works

Configure → Validate → Provision → Secure → Connect

CloudPilot handles capacity retries automatically. Once Oracle accepts the instance request, provisioning retries stop and optional server setup prepares the infrastructure for application deployment.

## Real-World Performance

Benchmarks from the successfully provisioned ARM64 server:

| Benchmark | Result |
|---|---|
| CPU — 2 threads | 2,549 events/sec |
| Memory throughput | 15.3 GiB/s |
| Sequential disk throughput | 49 MB/s |
| Download speed | 1.83 Gbps |
| Upload speed | 1.08 Gbps |

Results are specific to the tested environment and may vary.

## Technology Stack

Python · Oracle Cloud Infrastructure · Ubuntu · Bash · Docker · Tailscale · Glances · Windows WSL2

## Why I Built This

Oracle Cloud capacity limitations can make manual instance provisioning frustrating.

I built CloudPilot to automate the process, reduce manual intervention and create a reliable path from an unavailable instance to a working private cloud server.

The original implementation successfully provisioned an ARM64 instance on its 110th attempt and subsequently passed server configuration and reboot recovery checks.

## Project Status

- [x] Automated provisioning
- [x] Adaptive retry engine
- [x] Live dashboard
- [x] Cost safety checks
- [x] Secure server configuration
- [x] Private networking
- [x] Performance benchmarks
- [x] Reboot recovery
- [x] Real-world deployment
- [ ] General-purpose public installer
- [ ] Cross-platform compatibility testing

## Disclaimer

This is an independent project and is not affiliated with Oracle.
<img width="1920" height="1080" alt="Screenshot (630)" src="https://github.com/user-attachments/assets/d9f0cfe1-2649-40c7-bfe6-e63db00af999" />
<img width="1461" height="862" alt="Screenshot (631)" src="https://github.com/user-attachments/assets/994bb47e-296d-4648-a98e-573d2ea34629" />


Instance availability and free-tier eligibility depend on Oracle's policies, account configuration and regional capacity. Zero recorded charges during testing do not guarantee future zero-cost operation.

---

Built to make cloud infrastructure simpler, safer and more accessible.
