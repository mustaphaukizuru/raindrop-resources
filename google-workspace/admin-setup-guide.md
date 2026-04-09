# Google Workspace for Education — Admin Setup Guide

**Author:** Mustapha Ukizuru, IT Manager
**Institution:** Colegio de Excelencia Raindrop, Tlalnepantla, Estado de México
**Last Updated:** 2026
**Certification:** Google Certified Educator Level 2

---

## Overview

This guide documents the complete Google Workspace for Education setup implemented at Colegio de Excelencia Raindrop. It covers domain verification, organizational units, user provisioning, and core app configuration for a bilingual K-12 school environment.

---

## 1. Domain Verification

Before anything else, your school domain must be verified with Google.

**Steps:**
1. Log in to [admin.google.com](https://admin.google.com)
2. Go to **Account → Domains → Manage Domains**
3. Click **Add a domain**
4. Enter your school domain (e.g., `raindropmx.org`)
5. Choose verification method: **TXT record** (recommended)
6. Add the TXT record to your DNS provider (GoDaddy, Cloudflare, etc.)
7. Click **Verify** — can take up to 48 hours

**DNS TXT Record example:**
```
Type: TXT
Name: @
Value: google-site-verification=XXXXXXXXXXXXXXXXXXXXXXXX
TTL: 3600
```

---

## 2. Organizational Units (OUs)

Organize your school into OUs to apply different policies to different groups.

**Recommended OU Structure for a K-12 School:**

```
Raindrop School (root)
├── Students
│   ├── Preschool
│   ├── Primary (1st–6th)
│   ├── Secondary (7th–9th)
│   └── Preparatoria (10th–12th)
├── Staff
│   ├── Teachers
│   ├── Administrative
│   └── IT
└── Alumni
```

**How to create an OU:**
1. Admin Console → **Directory → Organizational Units**
2. Click **Create organizational unit**
3. Name it and assign it a parent OU
4. Repeat for each group

---

## 3. User Provisioning

### Naming Convention
Standardize email addresses for easy management:

| Role | Format | Example |
|---|---|---|
| Students | `firstname.lastname@raindropmx.org` | `maria.lopez@raindropmx.org` |
| Teachers | `t.lastname@raindropmx.org` | `t.ukizuru@raindropmx.org` |
| Admin staff | `admin.lastname@raindropmx.org` | `admin.garcia@raindropmx.org` |

### Bulk User Import via CSV
For large groups, use CSV import:

```csv
First Name,Last Name,Email Address,Password,Org Unit Path,Recovery Email
Maria,Lopez,maria.lopez@raindropmx.org,TempPass2026!,/Students/Secondary,parent@gmail.com
Carlos,Ruiz,carlos.ruiz@raindropmx.org,TempPass2026!,/Students/Secondary,parent2@gmail.com
```

**Steps:**
1. Admin Console → **Directory → Users**
2. Click **Bulk update users**
3. Download the CSV template
4. Fill in your data and upload
5. Users will receive a welcome email with login instructions

---

## 4. Core App Configuration

### Google Classroom
- Enable for all Students and Teachers OUs
- Disable for Administrative OU
- Set guardian email summaries to weekly

**Key settings:**
```
Admin Console → Apps → Google Workspace → Classroom
- Class membership: Teachers can create classes
- Guardian access: Enabled
- Student unenrollment: Teachers only
```

### Gmail
Configure for students with appropriate restrictions:

```
Admin Console → Apps → Google Workspace → Gmail
Students OU settings:
- External sending: Restricted to approved domains
- Chat in Gmail: Disabled for Primary students
- Confidential mode: Disabled for students
```

### Google Meet
```
Admin Console → Apps → Google Workspace → Google Meet
- Video calling: Enabled for all
- Recording: Enabled for Teachers only
- External participants: Teachers can invite
- Students cannot start meetings (host required)
```

### Google Drive
```
Admin Console → Apps → Google Workspace → Drive and Docs
- Sharing outside domain: Disabled for students
- Desktop Drive: Enabled for Teachers
- Storage: 100GB per user (Education Fundamentals)
```

---

## 5. Security Settings

### Password Policy
```
Admin Console → Security → Authentication → Password management
- Minimum length: 8 characters
- Require: Numbers + letters
- Enforce strong password: Yes
- Password reuse prevention: Last 5 passwords
- Session length: 8 hours for students, 24 hours for teachers
```

### 2-Factor Authentication
```
Enforce 2FA for:
- All Admin accounts: Required
- All Teacher accounts: Required
- Student accounts: Optional (recommended for Preparatoria)
```

### Device Management
```
Admin Console → Devices → Mobile & endpoints
- Android/iOS: Basic management enabled
- Chromebooks: Full management if applicable
- Screen lock required after: 5 minutes
```

---

## 6. Google Classroom Best Practices

Practices implemented at Raindrop to maximize digital learning outcomes:

**Classroom Organization:**
- One classroom per subject per grade
- Naming convention: `Subject - Grade - Year` (e.g., `CS - 9B - 2026`)
- Archive old classrooms at end of school year

**Assignment Workflow:**
1. Create assignment with clear rubric in Google Forms
2. Attach resources from Drive
3. Set due date + point value
4. Grade directly in Classroom with comments
5. Return grades with personalized feedback

**Parent Communication:**
- Enable guardian summaries
- Weekly digest of missing/upcoming work
- Include school IT helpdesk email in footer

---

## 7. Common Issues and Solutions

| Issue | Solution |
|---|---|
| Student can't log in | Reset password in Admin Console → Users → [Student] → Reset password |
| Classroom not visible | Check OU assignment — student must be in correct OU |
| Drive storage full | Admin Console → Reports → Storage → identify heavy users |
| Can't join Meet | Verify Meet is enabled for student OU |
| Emails going to spam | Add school domain to SPF/DKIM records in DNS |

---

## 8. Performance Results at Raindrop

After implementing this configuration:
- System downtime reduced by **30%**
- Teacher onboarding time reduced from 3 days to **4 hours**
- Student digital assignment submission rate increased to **95%**
- Website performance improved by **40%** after integrating with Google services

---

## Contact

**Mustapha Ukizuru** — IT Manager & Google Certified Educator L2
mustaphaukizuru@gmail.com | mustaphaukizuru.com
