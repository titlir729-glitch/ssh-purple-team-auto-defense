# ssh-purple-team-auto-defense
Purple-team lab simulating SSH brute-force attacks from Kali Linux (Hydra) with a zero-dependency Python engine that detects spikes in real time, blocks attacker IPs via iptables, and logs SIEM-ready JSON alerts
# Purple-Team SSH Brute-Force & Auto-Defense Lab

An end-to-end purple-team lab that demonstrates both **offensive emulation** (SSH dictionary attack from Kali Linux using Hydra) and **automated blue-team defense** (a zero-dependency Python engine that monitors `/var/log/auth.log` in real time, detects brute-force spikes within a sliding window, blocks offending IPs via `iptables`, and emits structured JSON alerts).

> Built to move beyond basic *"I ran an exploit"* labs by showing how to reproduce attacker behavior and engineer automated detection and containment.

---

## Lab Architecture

```text
[ Kali Linux (Attacker) ]                 [ Ubuntu / Debian (Target & Sensor) ]
         |                                                 |
         |--- Hydra SSH Brute-Force (Port 22) ----------->| OpenSSH (sshd)
         |                                                 |       |
         |                                                 |       v
         |                                                 | /var/log/auth.log
         |                                                 |       |
         |                                                 |       v
         |<-- Packets Silently Dropped (iptables DROP) ---| ssh_defender.py
                                                           |       |
                                                           |       v
                                                           | alerts.json (SIEM-ready)
```

* **Attacker VM:** Kali Linux running `hydra`
* **Target / Sensor VM:** Ubuntu Server / Debian Linux running OpenSSH, `rsyslog`, `iptables`, and Python 3
* **Network:** Isolated Host-Only or NAT virtual network (no public internet exposure)

---

## Project Structure

```text
ssh-purple-team-auto-defense/
├── ssh_defender.py               # Real-time log monitor, sliding-window detector & iptables blocker
├── alerts.json                   # Sample structured JSON alert generated during validation
├── screenshots/
│   ├── 01_hydra_baseline.png     # Red-team baseline attack cracking decoy credentials
│   ├── 02_auth_log.png           # Raw sshd failed authentication telemetry
│   ├── 03_live_containment.png   # Side-by-side live detection, block & attacker timeout
│   └── 04_iptables_alerts.png    # Proof of kernel DROP rule & JSON alert log
└── README.md
```

---

## How It Works

1. **Red-Team Baseline:** Simulated an SSH dictionary attack against a weak local decoy account (`victim`) from Kali Linux to confirm initial exposure and capture raw `sshd` log patterns.
2. **Real-Time Log Tailing:** `ssh_defender.py` uses only the Python standard library (`re`, `time`, `json`, `subprocess`, `collections`, `datetime`) to tail `/var/log/auth.log` continuously from the end of the file.
3. **Sliding-Window Thresholding:** Tracks per-IP failure timestamps using a `collections.deque`. By default, **5 failed attempts within 60 seconds** trigger containment—preventing false positives from occasional human typos.
4. **Automated Containment:** Upon hitting the threshold, the script runs `iptables -I INPUT -s <ATTACKER_IP> -j DROP`, silently dropping all subsequent traffic from the attacker at the kernel level before valid credentials are reached.
5. **Structured Alerting:** Writes timestamped JSON alert events to `alerts.json` for straightforward ingestion into SIEM platforms (Wazuh, Splunk, ELK).

---

## Quick Start

### Prerequisites
* Two Linux VMs on the same isolated network (e.g., Host-Only in VirtualBox/VMware)
* `openssh-server`, `rsyslog`, `iptables`, and `python3` on the Target VM
* `hydra` on the Attacker (Kali) VM

### 1. Start the Auto-Defense Engine (Target VM)
```bash
sudo python3 ssh_defender.py
```

### 2. Simulate the Brute-Force Attack (Attacker VM)
```bash
hydra -l victim -P passwords.txt -t 4 -V ssh://<TARGET_IP>
```

### 3. Verify Containment & Alerts (Target VM)
```bash
# Confirm the iptables DROP rule is active and catching packets
sudo iptables -L INPUT -n -v

# View the structured JSON alert
cat alerts.json
```

### 4. Reset the Firewall Rule (Cleanup)
```bash
sudo iptables -D INPUT -s <ATTACKER_IP> -j DROP
```

---

## Sample JSON Alert (`alerts.json`)

```json
{
  "timestamp": "2026-12-25T10:00:00+00:00",
  "event": "SSH_BRUTE_FORCE_DETECTED",
  "source_ip": "192.168.56.101",
  "target_user": "victim",
  "failed_attempts_in_window": 5,
  "action": "iptables DROP"
}
```

---

## Validation Screenshots

### 1. Red-Team Baseline (Before Defense)
Hydra successfully cracks the weak decoy credential (`victim:dragon`).
![Red Team Baseline](<img width="4096" height="3072" alt="beforedefense" src="https://github.com/user-attachments/assets/7084a698-5c98-4b83-b1f9-4afeaf9a81b8" />
)

### 2. Attack Telemetry (`/var/log/auth.log`)
Raw OpenSSH failure events generated by the brute-force attempt.
![Auth Log Telemetry](<img width="4096" height="3072" alt="beforedefense" src="https://github.com/user-attachments/assets/e7e48b4b-ca1c-4b81-b272-5131001c3f58" />
)

### 3. Live Detection & Containment
`ssh_defender.py` flags attempt `5/5`, inserts the `iptables DROP` rule, and cuts off Hydra before it reaches the valid password.
![Live Containment](<img width="4096" height="3072" alt="livedetection" src="https://github.com/user-attachments/assets/9f662357-5565-4bb0-b2bd-6b93b0b792ee" />
)

### 4. Proof of Enforcement (`iptables` & `alerts.json`)
Active kernel-level `DROP` rule with packet counters rising alongside the generated JSON alert.
![iptables and Alerts](<img width="4096" height="3072" alt="iptables" src="https://github.com/user-attachments/assets/6a4c3895-761b-41ef-ab8d-e31c81933469" />
)

---

## Defensive Takeaways & Future Enhancements

* **Containment vs. Root Cause:** Automated IP blocking stops noisy brute-force attacks in real time, while disabling password authentication (`PasswordAuthentication no` in `/etc/ssh/sshd_config`) and enforcing SSH key-based login eliminates password brute-forcing altogether.
* **Planned Improvements:**
  * Add TTL-based auto-unbanning to prevent permanent lockouts.
  * Support IPv6 addresses in regex parsing and `ip6tables`.
  * Forward alerts to a SIEM (Wazuh/ELK) or send instant webhook notifications (Discord/Slack).

---

## Disclaimer

This project was built strictly for **educational and defensive research** inside an isolated virtual lab environment. Do not run offensive tools against systems you do not own or have explicit permission to test.
