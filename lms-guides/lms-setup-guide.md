# LMS Setup Guide — Learning Management Systems for Schools

**Author:** Mustapha Ukizuru — IT Manager & Google Certified Educator L2
**Institution:** Colegio de Excelencia Raindrop, Mexico

---

## Overview

A Learning Management System (LMS) is a platform that centralizes all learning content, assignments, grades, and communication. This guide covers the two LMS platforms used and evaluated at Raindrop: Google Classroom (primary) and Moodle (advanced option).

---

## Platform Comparison

| Feature | Google Classroom | Moodle |
|---|---|---|
| Setup difficulty | Easy | Advanced |
| Cost | Free (Google EDU) | Free (self-hosted) |
| Hosting | Google Cloud | Your own server |
| Customization | Limited | Full |
| Integration with Google | Native | Via plugin |
| Mobile app | Excellent | Good |
| Best for | K-12, quick setup | University, complex courses |
| Offline access | Limited | Via app |

**Recommendation for Raindrop:** Google Classroom for day-to-day use, with Moodle consideration for Preparatoria-level courses.

---

## Google Classroom as Primary LMS

### Why Google Classroom Works for Raindrop

1. All students already have Google Workspace accounts
2. Zero additional cost
3. Integrates with Google Drive, Forms, Meet, and Docs
4. Guardian summaries keep parents informed automatically
5. Simple enough for all teachers to use regardless of technical level

### Full Feature Utilization Checklist

**Basic (All teachers should use):**
- [ ] Post all assignments in Classwork tab
- [ ] Use rubrics for grading
- [ ] Enable guardian summaries
- [ ] Post weekly announcements in Stream

**Intermediate (Recommended):**
- [ ] Create topics to organize assignments by unit
- [ ] Use Google Forms for quizzes (auto-graded)
- [ ] Reuse posts across classes to save time
- [ ] Use originality reports to check student work

**Advanced:**
- [ ] Set up grading categories (Homework, Exams, Projects)
- [ ] Integrate with Google Sites for class website
- [ ] Use add-ons (Pear Deck, Nearpod) for interactive lessons
- [ ] Export grades to school management system

---

## Moodle Setup (Advanced Schools)

### Server Requirements

```
Minimum:
- RAM: 4 GB
- Storage: 50 GB (more for video content)
- PHP: 8.0 or higher
- Database: MySQL 5.7+ or PostgreSQL 13+
- Web server: Apache or Nginx

Recommended for 500 students:
- RAM: 8 GB
- Storage: 200 GB SSD
- Separate database server
- CDN for media files (Cloudflare)
```

### Installation Steps (Linux/Ubuntu)

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install LAMP stack
sudo apt install apache2 mysql-server php php-mysql php-xml \
  php-mbstring php-curl php-zip php-gd php-intl -y

# Download Moodle
cd /var/www/html
sudo git clone https://github.com/moodle/moodle.git
sudo chmod -R 755 moodle

# Create database
mysql -u root -p
CREATE DATABASE moodledb DEFAULT CHARACTER SET utf8mb4;
CREATE USER 'moodleuser'@'localhost' IDENTIFIED BY 'StrongPassword123!';
GRANT ALL PRIVILEGES ON moodledb.* TO 'moodleuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

# Create moodledata folder
sudo mkdir /var/moodledata
sudo chmod 777 /var/moodledata

# Complete setup via browser:
# http://your-domain.com/moodle
```

### Essential Moodle Plugins for Schools

| Plugin | Purpose | Free? |
|---|---|---|
| Google OAuth | Login with Google accounts | ✅ |
| H5P | Interactive content | ✅ |
| BigBlueButton | Video conferencing | ✅ |
| Certificate | Auto-generate completion certificates | ✅ |
| Attendance | Track class attendance | ✅ |
| Grade Export | Export to Excel/CSV | ✅ |

---

## LMS Content Organization

### Course Structure Template

```
Course: Computer Science Grade 9B
│
├── 📋 Course Information
│   ├── Syllabus
│   ├── Grading Policy
│   └── Teacher Contact
│
├── 📚 Unit 1: Introduction to Python
│   ├── Lesson Video/Slides
│   ├── Reading Materials
│   ├── Exercise Files
│   ├── Quiz
│   └── Assignment
│
├── 📚 Unit 2: Control Flow
│   └── (same structure)
│
└── 📊 Resources
    ├── Python Cheatsheet
    ├── Useful Links
    └── Extra Practice
```

---

## Accessibility Considerations

All LMS content should be accessible to all students:

```
✅ Videos must have captions/subtitles
✅ PDFs must be text-based (not scanned images)
✅ Images must have alt text descriptions
✅ Color alone should not convey information
✅ Font size minimum 14px
✅ High contrast between text and background
✅ Keyboard navigation must work
```

---

## Performance Optimization

### Reducing Load Times

```
1. Compress images before uploading (use TinyPNG.com)
   - JPEG for photos: max 150 KB
   - PNG for graphics: max 100 KB

2. Use YouTube embeds instead of direct video uploads
   - Saves server storage
   - YouTube handles bandwidth

3. Enable browser caching in Moodle:
   Site Administration → Server → Caching → Enable MUC

4. Set up Cloudflare CDN (free tier)
   - Reduces load time by 40-60%
   - Adds HTTPS and DDoS protection
```

---

*Guide maintained by Mustapha Ukizuru — mustaphaukizuru.com*
