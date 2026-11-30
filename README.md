# MirrorBlast Malware Investigation

**Network Traffic Analysis & Command-and-Control Investigation**

A network traffic investigation of a MirrorBlast-associated infection using the `Zone1.pcap` capture from a TryHackMe training lab.

The investigation examines suspicious HTTP traffic, traces MSI payload delivery, inspects installer contents, analyses encoded host information, and investigates command-and-control (C2) communication to reconstruct the observed activity.

## Investigation Highlights

- Identified a suspicious redirect to a SharePoint-lookalike domain.
- Traced the delivery of two MSI installers through separate external endpoints.
- Examined MSI database tables to identify packaged files, installation paths, and custom actions.
- Decoded host information transmitted through HTTP requests.
- Investigated initial C2 registration and subsequent communication.
- Reconstructed the observed activity into an evidence-based timeline.

## Environment & Tools

| Category | Details |
|---|---|
| Environment | Kali Linux |
| Network analysis | Wireshark |
| MSI inspection | `msitools` |
| Evidence | `Zone1.pcap` |
| Additional utilities | Linux command-line tools, Base64 decoding |

## Investigation Report

The full investigation report documents the methodology, supporting evidence, traffic analysis, MSI inspection, reconstructed timeline, indicators of compromise, findings, and investigation limitations.

**[Read the full investigation report](investigation_report.md)**

## Project Details

- **Project type:** Network Traffic Analysis / Malware Investigation
- **Lab:** TryHackMe training environment
