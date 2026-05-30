# Wazuh SIEM Home Lab — Week 1

**Status:** 🟡 In build (target completion: Sun 31 May 2026)
**Time budget:** ~3 hours (Sunday)
**Cost:** $0 (open source + free VirtualBox)

## What I built *(updated when complete)*

A working Wazuh 4.9 all-in-one deployment running in an Ubuntu 22.04 ARM64 VirtualBox VM on my MacBook M1, with a self-monitoring Wazuh agent feeding the manager. End-to-end SIEM in one VM.

*(Dashboard screenshot will land here after Sunday's build.)*

## Architecture

```
[MacBook M1 host]
        |
    [VirtualBox 7]
        |
    [Ubuntu 22.04 ARM64 VM — 4 GB RAM, 2 CPU]
        |
        ├── Wazuh agent (self-monitoring this VM)
        ├── Wazuh manager (the brain)
        ├── Wazuh indexer (OpenSearch fork, storage)
        └── Wazuh dashboard (web UI at https://VM_IP)
```

## Stack

- Wazuh 4.9 (all-in-one)
- Ubuntu 22.04 LTS Server ARM64
- VirtualBox 7 on macOS 15.6
- Self-monitoring Wazuh agent (Linux Deb package, arm64)

## What I'll learn *(filled in after the lab)*

1. SIEM architecture — agent → manager → indexer → dashboard
2. Agent enrolment using one-time registration to prevent host spoofing
3. VirtualBox NAT vs Bridged Adapter networking trade-offs
4. DQL boolean operators: AND / OR / NOT, wildcards, comparison
5. Why 4 GB RAM minimum for all-in-one — the OpenSearch indexer is RAM-hungry

## Reference

This lab is documented step-by-step in [`week1_SUNDAY_unified_walkthrough`](../../../JJ_Cyber_2026/04_STUDY_AND_CERTS/lab_walkthroughs/) in my private build folder. Once complete, the publishable build notes will land here.

## What's next

- Week 2: install Splunk Free locally on the Mac, forward Wazuh alerts to it (see [`../splunk-wazuh-integration/`](../splunk-wazuh-integration/))
- Week 3: write a custom Wazuh rule
- Week 4: map detections to MITRE ATT&CK
