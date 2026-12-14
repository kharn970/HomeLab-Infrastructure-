# Changelog

Notable infrastructure changes to the lab, newest first.

## 2026-12-13

- Automation server (n8n) upgraded from 2.38.7 to 2.49.9, the current patched 2.x release, picking up the security fixes published since September. A full backup and a workflow and credential export were taken first and verified by SHA-256 in three locations, and the container was snapshotted before the change.
- The first upgrade attempt failed when the container's 10 GiB disk filled up during the install. Rolled back to the snapshot, grew the disk to 20 GiB, cleared the package cache and retried successfully. All workflows were confirmed present after the upgrade.
- Automation service hardened: it now restarts automatically on failure, its data directory is pinned so maintenance commands and the service always use the same database, and outbound usage telemetry is off.
- n8n 3.0 supports only Docker-based installs, so moving the automation server to the official container image is planned before upgrading to 3.x.

- ## 2026-11-29

- Honeypot sensor: NVMe power saving (APST and PCIe ASPM) disabled after the SSD dropped off the PCIe bus and left the sensor unresponsive for about 45 hours. Drive health checked (no media errors); the outage window is excluded from the 30-day statistics.
- Honeypot firewall: blocked one hosting network's address range at the WAN after it generated about 90% of all events (RDP brute force rotating across ten addresses, plus SYN flooding). The rule covers TCP and UDP and sits above the honeypot's port forwards.

## 2026-11-26

- Wi-Fi network firewall policies tightened: Wi-Fi is now blocked from both wired lab networks, with a single device-based exception that allows return traffic only. A broad rule allowing any internal device to reach that device was removed.

## 2026-11-24

- Proxmox node: the onboard Intel NIC (e1000e) hung and took the node and its guests offline, including the honeypot firewall. Segmentation offloads (TSO/GSO) disabled persistently as the fix. The backup server and automation containers now start at boot in an explicit order.

## 2026-11-22

- DMZ honeypot went live: T-Pot on a dedicated laptop behind the pfSense firewall VM, with Suricata IDS on the firewall and default-deny, rate-limited egress. See section 7 of the documentation.
- Added the DMZ honeypot to the main infrastructure documentation as section 7, with the network, Proxmox and security pages updated to match.
- Network and architecture diagrams updated to show the honeypot's physical path through the switch, the pfSense VM and its passthrough NIC.
- VLAN 99 moved from per-network isolation to explicit UniFi DMZ zone policies.
- pfSense updated to 2.9.2; DHCP moved from ISC to Kea.

## 2026-11-19

- pfSense VM: a spare PCIe NIC on a Proxmox node passed through as the DMZ interface, replacing a missing bridge that had been failing the VM's backups.

## 2026-11-17

- Backup verification now reads guest exclusions directly from the Proxmox backup job, so the daily report and the backup policy stay in sync.
- Disposable lab guests (Ubuntu test VM, pfSense lab firewall, Windows 11 workstation) excluded from nightly backups by policy.

## 2026-11-16

- Added automated monitoring with n8n: daily backup verification, stopped-guest alerts, disk-space thresholds and a weekly inventory diff.

## 2026-11-15

- Added VM 108 (security tooling, Kali Linux) on pve3, VLAN 3.
- Published the initial infrastructure documentation and inventory scripts.
