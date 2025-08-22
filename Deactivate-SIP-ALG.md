# Runbook: Deactivate SIP ALG on UDM with Policy Engine

**Problem:** The standard SIP ALG toggle under `Settings > Internet > Services` is ineffective when using the new zone-based firewall (Policy Engine).
**Solution:** Create a high-priority firewall rule that matches your VoIP traffic and bypasses the ALG processing.
**Core Principle:** The ALG is applied by default. A specific "Accept" rule placed *above* the default rules will allow matched traffic to pass through untouched, before the ALG can modify it.

---

## Prerequisites

1.  **Static IP Address:** Your SIP device (e.g., Siemens VoIP system) must have a **static IP address** assigned. This is non-negotiable for the rule to work reliably.
2.  **Access:** Admin access to the UniFi Network application.

---

## Procedure: Creating the Bypass Firewall Rule

Follow these steps exactly to create the rule that will de facto disable SIP ALG for your phone system.

| Step | Action | Screenshot / Note |
| :--- | :--- | :--- |
| **1** | Open the UniFi Network application and go to **Settings**. | |
| **2** | Select the **Security** tab, then **Firewall** > **Rules**. | |
| **3** | Click the **Create New Rule** button. | |
| **4** | **Configure the Basic Settings:** <ul><li>**Name:** `SIP - Bypass ALG for VoIP System`</li><li>**Description:** (Optional) e.g., `Allows SIP traffic from the Siemens PBX to pass without ALG modification.`</li><li>**Ruleset:** Select the appropriate ruleset (e.g., **LAN In**).</li><li>**Action:** **`Accept`**</li></ul> | **Critical:** The action must be `Accept`, not `Allow`. `Accept` lets the traffic through without further processing. |
| **5** | **Configure Protocols and Ports:** <ul><li>**Protocol:** `TCP/UDP`</li><li>**Source Port:** `Any`</li><li>**Destination Port:** `5060` (This is the standard SIP port. Add others if your system uses different ports, e.g., `5061` for SIP TLS).</li></ul> | |
| **6** | **Configure Source (This is the MOST important part):** <ul><li>**Type:** `Address / Port Group`</li><li>**Address:** Select the **static IP address of your SIP device**. For a single device, use a `/32` subnet (e.g., `192.168.1.50/32`).</li></ul> | This ensures the rule *only* affects your phone system and no other devices. |
| **7** | **Configure Destination:** <ul><li>**Type:** `Address / Port Group`</li><li>**Address:** `Any`</li></ul> | The rule applies to traffic going to any destination. |
| **8** | **Set Advanced Options (Crucial for Positioning):** <ul><li>**Rule Position:** `Place manually`</li><li>**Position:** `Above specific rule`</li><li>**Selected Rule:** Choose one of the **default "Allow" rules** (e.g., "Allow established/related").</li></ul> | **This is critical.** The rule must be evaluated *BEFORE* the default rules that have the ALG applied. |
| **9** | **Additional Settings:** <ul><li>**Logging:** `None` (To avoid filling your logs with every SIP packet).</li><li>**State:** `Enabled`</li></ul> | |
| **10** | Click **Apply Changes**. | The new rule will now be active. |

---

## Verification and Testing

1.  **Restart SIP Registration:** Restart the SIP service on your VoIP system or reboot it entirely. This forces it to re-register with your provider using the new network path.
2.  **Check Registration Status:** On your Siemens VoIP system, verify that it shows a "Registered" status with the Telekom SIP trunk.
3.  **Perform Test Calls:**
    *   Make an **outbound call** to an external number (e.g., your mobile phone).
    *   Have someone make an **inbound call** to your main number.
    *   Verify that audio is clear in **both directions** (no one-way audio).

**Expected Result:** If the rule is working correctly, registration will succeed and calls will have clear, bidirectional audio.

---

## Troubleshooting

| Symptom | Likely Cause | Solution |
| :--- | :--- | :--- |
| Registration still fails. | The rule is not matching the traffic. | Double-check the **Source IP** address is correct. Check the **Destination Port**. Check the **Ruleset** (it should likely be **LAN In**). |
| One-way audio persists. | The rule is correct for SIP (port 5060) but RTP media ports (e.g., 10000-20000) are still being affected. | 1. This confirms SIP ALG was the issue for signaling. <br> 2. Ensure your VoIP system's **RTP port range** is correctly forwarded via **Port Forwarding** rules in `Settings > Security > Advanced > Port Forwarding`. |
| Rule seems to have no effect. | The rule is placed too low in the priority order. | **Move the rule higher** in the list by editing it and choosing a rule higher up for the "Above specific rule" placement. |

---

## Important Notes

*   **No Global Off Switch:** In the Policy Engine, there is no global "disable SIP ALG" option. You must create bypass rules for specific traffic.
*   **Rule Specificity:** The more specific the rule (e.g., targeting a single IP), the safer it is. It prevents unintended consequences for other devices.
*   **Port Forwarding Still Required:** This rule stops the UDM from *modifying* SIP packets. You still need **Port Forwarding** rules to *direct* incoming SIP and RTP traffic from the internet to your VoIP system's internal IP address.