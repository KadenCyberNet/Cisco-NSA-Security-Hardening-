# Cisco NSA Security Hardening Lab

## Overview
Performed a vulnerability assessment on a Cisco Small Business Pro Network Security Appliance (NSA) at `198.28.56.18` (CorpNet_NSA) using **Security Evaluator 5.0**. Identified four security vulnerabilities and remediated all of them, bringing the device status from **"Needs Attention"** to **"Tests Passing"**.

---

## Tools Used
- Security Evaluator 5.0
- Cisco Small Business Pro Security Appliance Configuration Utility
- Windows 10 ITAdmin Workstation (`192.168.0.31`)

---

## Step 1 — Initial Vulnerability Scan

Launched Security Evaluator 5.0 and configured the target as an IPv4 Address (`198.28.56.18`). After running the scan, the device returned a status of **"Needs Attention"** with four issues flagged.


![02-target-ip-set](https://github.com/user-attachments/assets/0258f5dc-ae9c-4115-afd8-e23e30113348)

![03-initial-scan-needs-attention](https://github.com/user-attachments/assets/aba4af54-e213-4835-9d67-81bc2af3fa14)


| Issue | Severity | Detail |
|---|---|---|
| Default Admin Password | 🔴 Critical | Default password "cisco" still in use |
| Default Admin User | 🔴 Critical | Default username "cisco" still in use |
| Administrative Access: WAN | 🟡 Warning | Admin console accessible from WAN |
| Idle Timeout | 🟡 Warning | Timeout configured for 30 minutes — should be 15 or less |

---

## Step 2 — Accessed the NSA Configuration Utility

Navigated to the Cisco Small Business Pro Security Appliance Configuration Utility via browser at `https://198.28.56.18`. Logged in with the default cisco credentials to begin remediation.

![04-nsa-config-utility](https://github.com/user-attachments/assets/b496ac96-245b-4a49-91af-cc704c567da4)


---

## Step 3 — Located the Default Admin Account

Navigated to **Administration > Users > Domains**, then into **Users**. Found the existing default account with username `cisco`, First Name `cisco`, Last Name `ssl` — confirming the default credentials were still in place and needed to be replaced.

![06-default-cisco-user](https://github.com/user-attachments/assets/cf22afd4-c19b-4eaa-9c90-8ef239fd28a4)


---

## Step 4 — Renamed the Default Account and Set New Credentials

On the Users Configuration page, updated the default account with new identifying information and changed the password:

- **Username:** Jeffeyopp
- **First Name:** Jeffey
- **Last Name:** Opstien
- **User Type:** Administrator
- **Group:** SSL VPN
- Checked **"Check to Edit Password"**
- Entered current admin password to authorize the change
- Set a new strong password
- Reduced **Idle Timeout from 30 minutes to 15 minutes**

![07-new-account-created](https://github.com/user-attachments/assets/e3c1d4f5-51a3-406f-8cac-73ddc5d2ee7d)

![08-password-changed-timeout-set](https://github.com/user-attachments/assets/4f619cc7-7abb-44e8-a40c-dc828361ffce)

![09-user-list-operation-succeeded](https://github.com/user-attachments/assets/ed479e5e-15c9-4b34-8e11-a9041801586c)

---

## Step 5 — Restricted Admin Access to LAN Only

Navigated to **User Login Policies** for the Jeffeyopp account and enabled:

- ✅ **Deny Login from WAN Interface** — checked

This ensures the admin console can no longer be reached from outside the network, directly addressing the WAN access vulnerability flagged in the initial scan.


![10-wan-login-denied](https://github.com/user-attachments/assets/9f712616-ed72-4aa7-a8bc-285f7a5cabe2)


---

## Step 6 — Locked Admin Access to ITAdmin Workstation Only

Navigated to **User Policy By Source IP Address** and configured:

- Selected: **Allow Login only from Defined Addresses**
- Added: IP Address `192.168.0.31` / Mask Length `32`

This restricts admin login to only the ITAdmin workstation. Even if someone on the LAN had the credentials, they could not log in from any other machine.

![11-restricted-to-itadmin-ip](https://github.com/user-attachments/assets/391d63b2-af1a-4dbf-bb3f-0403af0c6470)


---

## Step 7 — Re-ran Vulnerability Scan to Verify

Re-ran Security Evaluator 5.0 against `198.28.56.18`. All four issues were resolved. Status changed from **"Needs Attention"** to **"Tests Passing"**.

![12-rescan-tests-passing](https://github.com/user-attachments/assets/caa905e6-77e6-47bc-9f1e-1cd5f72fc541)


| Check | Result |
|---|---|
| Default Admin Password | ✅ Changed |
| Default Admin User | ✅ Renamed |
| Administrative Access: WAN | ✅ LAN only — WAN denied |
| Administrative Access: Computers | ✅ Restricted to 1 machine (192.168.0.31) |
| Idle Timeout | ✅ Set to 15 minutes |

---

## Key Takeaways

- **Default credentials** on network appliances are one of the most common and easily exploited real-world vulnerabilities — changing them is the first thing that should happen on any new device
- **Admin interfaces should never be exposed to the WAN** — if an attacker can reach the management page from the internet, a password is the only thing standing between them and full device control
- **Idle timeouts** limit the window of exposure if an admin session is left open on an unattended machine
- **Restricting access by source IP** adds a strong extra layer of protection — even with valid credentials, an attacker cannot log in from an unauthorized machine
