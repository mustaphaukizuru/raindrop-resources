# School IT Infrastructure — Technical Documentation

**Author:** Mustapha Ukizuru, IT Manager
**Institution:** Colegio de Excelencia Raindrop
**Classification:** Internal IT Reference
**Last Updated:** 2026

---

## Infrastructure Overview

Colegio de Excelencia Raindrop operates a hybrid IT environment combining on-premise network infrastructure with cloud-based services (Google Workspace for Education) to support PreK–12 education across 4 grade levels and approximately 500 students and 40 staff members.

---

## Network Architecture

```
Internet (ISP)
      │
   [Router/Firewall]
      │
   [Core Switch]
      ├── [Access Switch 1] — Admin Building
      │       ├── Admin PCs (10)
      │       └── Reception terminals (2)
      │
      ├── [Access Switch 2] — Computer Lab
      │       ├── Student PCs (30)
      │       └── Teacher workstation (1)
      │
      ├── [Access Switch 3] — Classrooms Wing A
      │       ├── Smart boards (6)
      │       └── Teacher PCs (6)
      │
      ├── [Access Switch 4] — Classrooms Wing B
      │       ├── Smart boards (6)
      │       └── Teacher PCs (6)
      │
      └── [Wireless Controllers]
              ├── AP Zone 1 — Admin
              ├── AP Zone 2 — Computer Lab
              ├── AP Zone 3 — Wing A
              ├── AP Zone 4 — Wing B
              └── AP Zone 5 — Common areas
```

---

## Network Configuration

### IP Addressing Scheme

| VLAN | Subnet | Range | Purpose |
|---|---|---|---|
| VLAN 10 | 192.168.10.0/24 | .10.1–.10.50 | Admin & Staff |
| VLAN 20 | 192.168.20.0/24 | .20.1–.20.60 | Computer Lab |
| VLAN 30 | 192.168.30.0/24 | .30.1–.30.50 | Classroom devices |
| VLAN 40 | 192.168.40.0/24 | .40.1–.40.200 | Student WiFi |
| VLAN 99 | 192.168.99.0/24 | .99.1–.99.10 | Management |

### Key Static IPs

| Device | IP Address | Location |
|---|---|---|
| Main Router | 192.168.1.1 | Server room |
| Core Switch | 192.168.99.2 | Server room |
| DNS Server (Google) | 8.8.8.8 / 8.8.4.4 | External |
| Web Server | 192.168.10.5 | Server room |
| Print Server | 192.168.10.10 | Admin building |

---

## Server Room Inventory

| Device | Model | Purpose | OS |
|---|---|---|---|
| Main Server | Dell PowerEdge T40 | File server, local backup | Ubuntu 22.04 LTS |
| Web Server | Raspberry Pi 4 (8GB) | Local web hosting | Ubuntu Server |
| NAS | Synology DS220+ | Backup storage (4TB) | DiskStation |
| UPS | APC Back-UPS 1500VA | Power protection | — |

---

## Devices Inventory

| Category | Quantity | Model | OS | Location |
|---|---|---|---|---|
| Student PCs | 30 | Lenovo ThinkCentre | Windows 10 | Computer Lab |
| Teacher PCs | 12 | HP EliteDesk | Windows 10 | Classrooms |
| Admin PCs | 10 | HP ProDesk | Windows 10 | Admin |
| Smart boards | 12 | Viewsonic IFP65 | Android | Classrooms |
| Printers | 4 | HP LaserJet | — | Admin/Lab |
| Access Points | 5 | TP-Link EAP245 | — | Throughout |

---

## Maintenance Procedures

### Daily Checks (10 minutes)
```
[ ] Internet connectivity test (ping google.com)
[ ] Check backup job status (Synology NAS)
[ ] Review error logs on main server
[ ] Verify all APs are online (TP-Link Omada controller)
```

### Weekly Maintenance (30 minutes)
```
[ ] Windows Update check on all teacher PCs
[ ] Google Admin Console — check for alerts
[ ] Clear print queue if stuck jobs
[ ] Check UPS battery status
[ ] Review Google Workspace storage usage
```

### Monthly Maintenance (2 hours)
```
[ ] Full backup verification — restore test
[ ] Update antivirus definitions
[ ] Review user accounts — disable inactive accounts
[ ] Check firewall rules and logs
[ ] Review bandwidth usage reports
[ ] Clean computer lab (dust, keyboards)
```

---

## Incident Response Procedures

### Internet Down
1. Check router LEDs — is WAN light on?
2. Ping ISP gateway: `ping 200.XXX.XXX.1`
3. If no response → call ISP support line
4. If gateway responds → restart router
5. If still down → check DNS: `nslookup google.com 8.8.8.8`
6. Document incident with time and resolution

### PC Won't Turn On
1. Check power cable and outlet
2. Check power strip / surge protector
3. Try different outlet
4. If still no response → check internal connections
5. If hardware failure → log ticket and replace from spare inventory

### Student Can't Log into Google
1. Verify they are using `@raindropmx.org` account
2. Check if account exists: Admin Console → Users → search
3. Reset password if needed
4. Check if account is suspended
5. Verify OU assignment

### Network Speed Issues
1. Run speed test: [speedtest.net](https://speedtest.net)
2. Check how many users are connected (TP-Link Omada)
3. Identify bandwidth-heavy applications
4. Check for unauthorized devices on network
5. Restart affected access point if needed

---

## Website Infrastructure

The school website (colegioraindrop.edu.mx) is hosted externally:

| Component | Details |
|---|---|
| Hosting | External web host |
| CMS | WordPress |
| SSL | Let's Encrypt (auto-renewed) |
| CDN | Cloudflare |
| DNS | Cloudflare |
| Backup | Weekly automated backup |

**Performance improvements implemented:**
- Cloudflare CDN enabled → **40% faster load time**
- Image compression (WebP format) → reduced page size by 60%
- Browser caching enabled
- GZIP compression enabled
- Lazy loading for images

---

## IT Helpdesk Procedures

### How to Submit a Ticket
Teachers and staff submit IT requests via:
1. Email: it@raindropmx.org
2. In person: IT office, Room 102
3. Emergency: Direct call to IT Manager

### Priority Levels

| Priority | Response Time | Examples |
|---|---|---|
| Critical | 30 minutes | Internet down, server down, class cannot proceed |
| High | 2 hours | PC not working, projector down |
| Medium | Same day | Software issue, printer problem |
| Low | 3 days | New software request, cable management |

### Common Requests and Solutions

| Request | Solution | Time |
|---|---|---|
| Forgot Google password | Reset in Admin Console | 5 min |
| Can't print | Check print queue, restart spooler | 10 min |
| PC running slow | Clear temp files, restart | 15 min |
| Need new software | Submit request, IT evaluates and installs | 1-3 days |
| USB not recognized | Check USB port, try different port | 5 min |

---

## Results Summary

Key improvements achieved since taking over IT management (December 2022):

| Metric | Before | After | Improvement |
|---|---|---|---|
| System downtime | ~15 hrs/month | ~10 hrs/month | **30% reduction** |
| Website load time | 8.2 seconds | 4.9 seconds | **40% faster** |
| IT ticket resolution | 2-3 days avg | Same day avg | **70% faster** |
| Google Workspace adoption | 30% of staff | 95% of staff | **217% increase** |
| Digital assignment submission | 40% | 95% | **138% increase** |

---

*This document is maintained by the IT Department. Last reviewed: April 2026.*
