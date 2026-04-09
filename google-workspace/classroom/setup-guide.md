# Google Classroom — Complete Setup Guide for Schools

**Author:** Mustapha Ukizuru — Google Certified Educator Level 2
**Institution:** Colegio de Excelencia Raindrop, Mexico
**Last Updated:** 2026

---

## Overview

Google Classroom is a free learning management system that connects teachers and students in one place. This guide walks through the complete setup process used at Colegio de Excelencia Raindrop, where we integrated Google Workspace for Education across all grade levels (PreK–Preparatoria).

---

## Prerequisites

- Google Workspace for Education account (free for schools)
- All teachers and students must have school Google accounts
- School administrator must enable Google Classroom in the Admin Console

---

## Part 1: Admin Console Setup

### Step 1 — Enable Google Classroom

1. Go to [admin.google.com](https://admin.google.com)
2. Navigate to **Apps → Additional Google Services**
3. Find **Classroom** and set status to **ON for everyone**
4. Click **Save**

### Step 2 — Configure Permissions

Navigate to **Apps → Google Workspace → Classroom → General Settings**:

| Setting | Recommended Value | Reason |
|---|---|---|
| Who can create classes | Teachers only | Prevents student-created classes |
| Student unenrollment | Only teachers | Maintains enrollment control |
| Guardian email summaries | On | Keeps parents informed |
| Class membership | Domain users only | Security |

### Step 3 — Organizational Units (OUs)

Create OUs to manage permissions by group:
```
School Domain
├── Teachers
│   ├── Primary Teachers
│   └── Secondary Teachers
├── Students
│   ├── Grade 1-6 (Primary)
│   ├── Grade 7-9 (Secondary)
│   └── Grade 10-12 (Preparatoria)
└── Admins
```

---

## Part 2: Teacher Setup

### Creating Your First Class

1. Go to [classroom.google.com](https://classroom.google.com)
2. Click the **+** button → **Create class**
3. Fill in:
   - **Class name:** e.g., "Computer Science 9B — 2026"
   - **Section:** e.g., "Group B"
   - **Subject:** Computer Science
   - **Room:** Lab 3

### Customizing Your Class

- Click the **header image** to choose a theme (use school colors)
- Navigate to **Settings** (gear icon) to configure:
  - Grading period
  - Grade categories (Homework 30%, Exams 50%, Projects 20%)
  - Guardian summaries (weekly recommended)

### Class Naming Convention (Raindrop Standard)

```
[Subject] [Grade][Group] — [Year]

Examples:
- Computer Science 9B — 2026
- Mathematics 7A — 2026
- English Language 10C — 2026
```

---

## Part 3: Student Enrollment

### Method 1 — Class Code (Fastest)

1. In your class, go to the **Students** tab
2. Share the **Class Code** with students
3. Students go to classroom.google.com → click **+** → **Join class** → enter code

### Method 2 — Email Invitation

1. Go to **Students** tab → click **Invite Students**
2. Type student email addresses
3. Students receive invitation email

### Method 3 — Admin Bulk Import

For large-scale setup, use Google Admin:
1. Admin Console → **Classroom** → **Manage Classes**
2. Upload CSV with class and student data
3. Best for beginning of school year

---

## Part 4: Creating Assignments

### Assignment Types

| Type | Best Used For | Grading |
|---|---|---|
| Assignment | Projects, essays, coding exercises | Points or rubric |
| Quiz assignment | Tests using Google Forms | Auto-graded |
| Question | Quick polls or discussion | Manual |
| Material | Notes, readings, videos | No grade |

### Assignment Best Practices

```
Assignment Title Format:
[Unit Number] — [Title] — [Due Date]
Example: "Unit 3 — Functions Exercise — Due April 15"

Description should include:
✓ Clear instructions (3-5 bullet points)
✓ What to submit (file type, naming convention)
✓ Grading criteria
✓ Resources/links needed
```

### Rubric Setup

1. When creating assignment → click **Rubric**
2. Add criteria (e.g., "Code runs correctly", "Good comments", "Follows naming conventions")
3. Set point values per criterion
4. Students can view rubric before submitting

---

## Part 5: Grading Workflow

### Efficient Grading Steps

1. Open assignment → click **View Assignment**
2. Use the **Student Work** panel (left side) to switch between students
3. Leave **private comments** on each submission
4. Use **suggested grades** from rubric
5. Click **Return** when done — student receives grade notification

### Grade Import to School System

1. Go to **Grades** tab in the class
2. Click the **settings gear** → **Copy all grades to Google Sheets**
3. Use the exported sheet to import into official school grading system

---

## Part 6: Communication

### Announcements

Use the **Stream** tab for:
- Daily reminders
- Schedule changes
- Motivational messages
- Resource links

```
Best practice: Post announcements at consistent times.
At Raindrop we post every Monday morning with the week's agenda.
```

### Private Comments

Use private comments to:
- Give personalized feedback
- Communicate with individual students
- Keep sensitive feedback private

---

## Part 7: Guardian Summaries

Enable automatic weekly emails to parents:

1. **Settings** → **Guardian summaries** → **On**
2. Frequency: **Weekly** (send every Friday)
3. Content includes: Missing work, upcoming work, class activity

### Parent Invitation

1. Go to **Students** tab
2. Click student name → **Invite guardians**
3. Enter parent/guardian email

---

## Troubleshooting Common Issues

| Problem | Solution |
|---|---|
| Student can't join class | Check they are using school Google account, not personal |
| Assignment not showing | Check the scheduled date/time |
| Grades not syncing | Refresh browser, check Grade Settings |
| Can't attach files | Check Google Drive storage quota |
| Guardian not receiving emails | Check spam folder, re-send invitation |

---

## Quick Reference Card

```
TEACHER SHORTCUTS:
Create Assignment:  + → Assignment
Grade Work:        Classwork → View Assignment → Student Work
Post Announcement: Stream → Share something with your class
View Grades:       Grades tab

STUDENT SHORTCUTS:
Join Class:        + → Join class → Enter code
Submit Work:       Classwork → Open assignment → Add/create → Turn in
View Grade:        Classwork → View your work
```

---

## Resources

- [Google Classroom Help Center](https://support.google.com/edu/classroom)
- [Google for Education Training](https://edu.google.com/teacher-center)
- [Classroom Community Forum](https://support.google.com/edu/classroom/community)

---

*Guide maintained by Mustapha Ukizuru — mustaphaukizuru.com*
