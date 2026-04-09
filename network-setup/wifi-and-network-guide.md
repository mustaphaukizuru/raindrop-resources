# School Network Setup Guide

**Author:** Mustapha Ukizuru, IT Manager
**Institution:** Colegio de Excelencia Raindrop
**Purpose:** Reference guide for network configuration and troubleshooting

---

## WiFi Networks at Raindrop

| Network Name (SSID) | Purpose | Access |
|---|---|---|
| `Raindrop-Staff` | Teachers and admin | Password required (staff only) |
| `Raindrop-Lab` | Computer lab (wired + WiFi) | Auto-login (domain joined) |
| `Raindrop-Student` | Student devices | Password provided by teacher |
| `Raindrop-Guest` | Visitors, parents | Limited bandwidth, time-limited |

---

## Connecting to School WiFi

### For Teachers (Staff Network)
1. Select `Raindrop-Staff` from WiFi list
2. Password: Contact IT Department (not shared in this document)
3. Your device will be remembered for 30 days

### For Students (Student Network)
1. Select `Raindrop-Student` from WiFi list
2. Teacher provides password each session
3. Password changes monthly for security

### Troubleshooting WiFi Connection

**Can't see the network?**
- Move closer to an access point
- Restart WiFi on your device
- The network may be on 5GHz — check if your device supports it

**Connected but no internet?**
- Forget the network and reconnect
- Check if the password has been changed
- Report to IT if problem persists

---

## Computer Lab Network Setup

The computer lab uses a mix of wired and wireless connections:

- **PCs 1-30:** Wired Ethernet (Gigabit) — preferred for stability
- **Teacher workstation:** Wired Ethernet
- **Student tablets (if used):** WiFi via `Raindrop-Lab`

### Domain Login (School PCs)
All school PCs are domain-joined. Students log in with their school Google credentials via Chrome OS or Windows + Google Account integration.

```
Username: firstname.lastname@raindropmx.org
Password: School Google password
```

---

## Bandwidth Management

The school internet connection is shared across all users. To ensure fair access, the following bandwidth rules are applied via the router's QoS (Quality of Service) settings:

| Priority | Service | Max Bandwidth |
|---|---|---|
| High | Google Classroom, Meet, Workspace | No limit |
| Medium | Educational websites, YouTube EDU | 50% share |
| Low | Social media, streaming | 10% share (blocked during class hours) |
| Blocked | Gaming platforms, adult content | Blocked 24/7 |

---

## Blocked Content Policy

The school firewall blocks the following categories during school hours (7:00 AM – 4:00 PM):

- Social media (Facebook, Instagram, TikTok, Twitter)
- Online gaming platforms
- Video streaming (Netflix, Amazon Prime) — except YouTube
- Adult content (all categories)
- Torrent sites and VPN services

**Exceptions can be requested** by teachers for specific educational purposes (e.g., a teacher needs to access a specific video resource on a blocked platform).

---

## Printer Setup

### Adding a Network Printer (Windows)

1. Open **Settings → Devices → Printers & Scanners**
2. Click **Add a printer**
3. Select **The printer I want isn't listed**
4. Choose **Add a printer using a TCP/IP address**
5. Enter the printer IP address (see IT for your floor's printer IP)
6. Follow the wizard to complete setup

### Common Printer Issues

| Problem | Solution |
|---|---|
| Print job stuck | Open print queue → Cancel all jobs → Restart printer |
| "Offline" status | Right-click printer → See what's printing → Use printer online |
| Low toner warning | Report to IT — do not attempt to replace yourself |
| Paper jam | Follow printer's jam removal guide (posted near each printer) |

---

## Remote Support

When IT needs to access your computer remotely for troubleshooting:

**Approved remote tools:**
- Google Remote Desktop (chrome.google.com/webstore → Remote Desktop)
- AnyDesk (for admin computers only)

**You must ALWAYS be present** when remote access is active. Close all personal windows before starting a remote session.

---

## Emergency Procedures

### Total Internet Outage
1. IT Manager notified immediately
2. Teachers switch to offline activities
3. Google Drive offline mode activates automatically (if set up)
4. IT contacts ISP and reports estimated recovery time

### Power Outage
1. UPS (Uninterruptible Power Supply) keeps server room running for 30 minutes
2. Controlled shutdown of servers if power not restored within 20 minutes
3. PCs and devices are shut down immediately
4. IT performs system check before resuming normal operations

---

*Last reviewed and updated: April 2026 — Mustapha Ukizuru, IT Manager*
