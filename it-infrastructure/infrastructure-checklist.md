# School IT Infrastructure Checklist

**Author:** Mustapha Ukizuru — IT Manager
**Institution:** Colegio de Excelencia Raindrop, Mexico
**Purpose:** Annual and semester IT audit reference

---

## Overview

This checklist documents the IT infrastructure maintenance schedule and audit criteria used at Colegio de Excelencia Raindrop. It covers network, hardware, software, security, and Google Workspace administration.

Results: Reduced system downtime by 30%+ and improved website performance by 40% since implementation.

---

## 1. Network Infrastructure

### Monthly Checks

- [ ] Router firmware updated to latest version
- [ ] WiFi signal strength tested in all classrooms (min. -70 dBm)
- [ ] Bandwidth utilization reviewed (peak hours: 8-10am, 12-2pm)
- [ ] Firewall rules reviewed and unnecessary ports closed
- [ ] DNS filtering (content filter) logs reviewed
- [ ] VPN certificates valid and working
- [ ] Internet speed test: minimum 50 Mbps download for 100+ users

### Network Zones Configuration

```
Recommended network segmentation:
├── Staff VLAN (VLAN 10) — 192.168.10.0/24
│   Full internet + internal systems access
│
├── Student VLAN (VLAN 20) — 192.168.20.0/24
│   Internet with content filtering
│   Block: gaming, social media during class hours
│
├── Guest VLAN (VLAN 30) — 192.168.30.0/24
│   Internet only, isolated from internal network
│   For parent visits, events
│
└── IoT/Devices VLAN (VLAN 40) — 192.168.40.0/24
    Printers, smart boards, cameras
```

### Uptime Monitoring

Tools used at Raindrop:
- **UptimeRobot** (free) — monitors key internal servers
- **Google Admin Reports** — monitors Workspace availability
- Alert email sent to IT manager if downtime exceeds 5 minutes

---

## 2. Hardware Inventory

### Device Tracking Sheet

| Device | Model | Serial | Location | Last Service | Condition |
|---|---|---|---|---|---|
| PC-LAB-01 | HP ProDesk 400 | ABC123 | Computer Lab | Jan 2026 | Good |
| PROJECTOR-01 | Epson EB-X41 | DEF456 | Classroom 9B | Nov 2025 | Good |
| PRINTER-01 | HP LaserJet | GHI789 | Admin Office | Dec 2025 | Fair |

### Semester Hardware Audit

- [ ] All computers inventoried and labeled
- [ ] Keyboards and mice functional on all lab computers
- [ ] Projector bulb hours checked (replace at 2000 hours)
- [ ] Printers have adequate toner (order when below 20%)
- [ ] Smart board calibration verified
- [ ] UPS batteries tested (replace every 3 years)
- [ ] Surge protectors inspected for damage
- [ ] Cables organized and labeled

### Hardware Lifecycle Policy

```
Replacement schedule:
- Desktop computers: 5 years
- Laptops: 4 years
- Printers: 7 years
- Projectors: 6 years (or 2000 lamp hours)
- Network switches: 7 years
- Routers/APs: 5 years
```

---

## 3. Software & Licenses

### Monthly Software Checks

- [ ] Operating system updates applied to all computers
- [ ] Antivirus definitions updated (auto-update enabled)
- [ ] Adobe Reader / Office updated
- [ ] Browser (Chrome) updated on all machines
- [ ] Unnecessary software removed

### License Inventory

| Software | License Type | Seats | Expiry | Renewal Cost |
|---|---|---|---|---|
| Google Workspace for Education | Free (EDU) | Unlimited | N/A | $0 |
| Microsoft Office | Volume License | 50 | Aug 2026 | Review |
| Antivirus (ESET) | School License | 100 | Dec 2026 | $X |
| Adobe Acrobat | Subscription | 5 | Monthly | $X |

---

## 4. Security

### Daily Security Habits

- [ ] Failed login attempts reviewed in Google Admin
- [ ] Suspicious email reports from staff followed up
- [ ] New user accounts verified before creation

### Monthly Security Audit

- [ ] Google Admin → Security → Security Health Check completed
- [ ] Inactive accounts identified and disabled
- [ ] 2FA enforcement verified for staff accounts
- [ ] File sharing audit (no files shared "Anyone on the internet" unless intended)
- [ ] Google Meet recordings audit
- [ ] External apps with Google Workspace access reviewed

### Annual Security Review

- [ ] IT security policy document updated
- [ ] Staff cybersecurity training completed
- [ ] Student digital safety orientation completed (start of year)
- [ ] Data breach response plan reviewed
- [ ] Backup restore test performed
- [ ] Network penetration test (if budget allows)

### Password Policy (Enforced via Google Admin)

```
Settings → Directory → Password management:
- Minimum length: 8 characters
- Allow password reuse: No
- Require strong password: Yes
- Force reset every: 180 days (staff), Never (students)
- 2FA: Required for staff, optional for students
```

---

## 5. Google Workspace Administration

### Monthly Admin Tasks

- [ ] New student/staff accounts created for new enrollments
- [ ] Graduated/departed users accounts suspended (not deleted)
- [ ] Google Classroom: inactive classes archived
- [ ] Storage usage reviewed — alert users over 80% quota
- [ ] Admin audit log reviewed for unusual activity

### Beginning of Year Checklist

- [ ] Create new student accounts for incoming year
- [ ] Assign students to correct Organizational Units (grade level)
- [ ] Reset passwords for returning students
- [ ] Create Google Classroom classes for all teachers
- [ ] Update school directory information
- [ ] Configure Guardian summaries for parents
- [ ] Send student/parent account setup instructions

### End of Year Checklist

- [ ] Archive all Google Classroom classes
- [ ] Export grades to school system
- [ ] Suspend graduated student accounts
- [ ] Back up critical Google Drive folders
- [ ] Update staff accounts for teacher changes
- [ ] Review and renew licenses expiring over summer

---

## 6. Website Maintenance (colegioraindrop.edu.mx)

### Monthly Website Checks

- [ ] Page load speed tested (target: < 3 seconds) — use GTmetrix
- [ ] Mobile responsiveness verified
- [ ] All links checked (no 404 errors) — use Screaming Frog
- [ ] SSL certificate valid (auto-renews but verify)
- [ ] Contact forms tested
- [ ] Enrollment/pre-enrollment forms functional
- [ ] Google Analytics data reviewed
- [ ] WordPress core + plugins updated

### Performance Metrics Tracked

```
Current performance (post-optimization):
- Page load time: 1.8s (improved from 3.0s = 40% improvement)
- Core Web Vitals: All green
- Mobile score: 92/100
- Uptime: 99.7% (30-day average)

Tools used:
- GTmetrix for performance
- Google Search Console for SEO
- UptimeRobot for availability
- Cloudflare for CDN and security
```

---

## 7. Backup Strategy

### Backup Schedule

| Data | Frequency | Method | Retention |
|---|---|---|---|
| Google Workspace | Weekly | Google Takeout | 1 year |
| Website files | Daily | Hosting backup | 30 days |
| Website database | Daily | phpMyAdmin export | 30 days |
| Device images | Quarterly | Clonezilla | 2 copies |
| IT documentation | Monthly | Google Drive | Permanent |

### 3-2-1 Backup Rule

```
3 copies of data
2 different storage types
1 offsite location

At Raindrop:
- Copy 1: Google Drive (cloud)
- Copy 2: External hard drive (on-site, IT office)
- Copy 3: Second external drive (kept off-site with director)
```

---

## Contact & Escalation

```
IT Support Contacts:
Primary IT Manager: Mustapha Ukizuru
Email: mustaphaukizuru@gmail.com
Phone: +52 55 4056 2833

School Technical Support: contact@raindropmx.org

Google Workspace Support: support.google.com/a
ISP Support: [ISP contact]
Hosting Support: [hosting contact]
```

---

*Checklist maintained by Mustapha Ukizuru — mustaphaukizuru.com*
