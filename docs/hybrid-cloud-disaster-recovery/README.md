# Secure Hybrid Cloud Infrastructure & Automated Disaster Recovery

December 2026 · Functional proof of concept

I implemented a virtualized hybrid cloud lab connecting two independent Ubuntu storage workloads to AWS using a Linux firewall and WireGuard. Both archives were retrieved from S3, validated and extracted without overwriting live data.

## Architecture

```mermaid
flowchart LR
 A[Storage VMs] --> B[Linux firewall]
 B -->|WireGuard| C[EC2 staging]
 C -->|IAM-authorized HTTPS| D[S3]
```

Apple Silicon VirtualBox host, Windows administration workstation, four internal network segments including management and reserved services. AWS Ohio VPC, EC2 t3.micro and private S3 bucket. Default-deny forwarding, restricted SSH, separate SMB identities, SMB3 encryption and source-restricted SFTP chroots.

## Backup workflow

Timestamped compressed archives → SFTP partial upload → ready rename → root processing → S3 upload → SHA-256 comparison → verified staging cleanup. Independent 2 GiB staging filesystems limit disk consumption. Original source files remain untouched. A scoped IAM role avoids permanent AWS access keys. No NAT gateway; $65 monthly budget alerts are not a spending cap.

## Evidence

| Test | Result |
|---|---|
| Both local archive transfers | Verified |
| Staged test-file SHA-256 checks | Verified |
| Archive recovery and extraction | 2/2 passed |
| Bounded staging and permissions | Verified |
| Unattended execution and lifecycle application | Pending confirmation |
| Full network isolation and proactive alerts | Outstanding |

## Troubleshooting

Resolved SSH configuration errors, Samba credential conflicts, mismatched backup keys and a missing systemd timer. Verbose SSH logs identified a key-exchange stall; tunnel MTU was reduced to 1280 and later transfers succeeded. MTU is a likely rather than conclusively demonstrated cause.

## Operations and next steps

Inspect VPN handshake, filesystem capacity, timers and journald. Retrieve selected archive from S3, validate gzip integrity, extract separately and compare source checksums before controlled restoration. Confirm scheduled execution and lifecycle rules, test isolation and reboot persistence, implement scalable incremental backups beyond the current 1 GiB lab guard, strengthen file handoff and configure proactive alerts.

AI-assisted scripting and troubleshooting guidance; hands-on execution and observed test validation by the project operator. Private identifiers, credentials and business branding omitted. This is not the planned physical Cat6/Proxmox deployment or a production-ready system.
