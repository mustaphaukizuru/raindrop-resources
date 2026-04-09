# Google Forms — Digital Assessments & Quizzes Guide

**Author:** Mustapha Ukizuru — Google Certified Educator Level 2
**Institution:** Colegio de Excelencia Raindrop, Mexico

---

## Overview

Google Forms transforms paper-based assessments into auto-graded digital quizzes with instant results and built-in analytics. This guide covers how we use Forms for quizzes, exams, attendance, surveys, and feedback at Raindrop.

---

## Creating a Quiz

### Step 1 — Set Up Quiz Mode

1. Create a new Form at [forms.google.com](https://forms.google.com)
2. Click **Settings** → **Quizzes** → Toggle **Make this a quiz: On**
3. Configure:
   - **Release grade:** Immediately after submission (for auto-graded)
   - **Respondent can see:** Missed questions, correct answers, point values

### Step 2 — Question Types for Assessments

| Question Type | Best For | Auto-graded? |
|---|---|---|
| Multiple choice | Factual recall, concepts | ✅ Yes |
| Checkboxes | Multiple correct answers | ✅ Yes |
| Short answer | Keywords, code output | ✅ Yes (exact match) |
| Paragraph | Essay, explanation | ❌ Manual |
| Dropdown | Vocabulary matching | ✅ Yes |
| Linear scale | Opinion/rating | ❌ Manual |

### Step 3 — Setting Correct Answers & Points

1. Click the question → **Answer key** (bottom left)
2. Select the correct answer(s)
3. Set point value (e.g., 5 points per question)
4. Add feedback for correct/incorrect answers:
   ```
   Correct answer feedback: "Great! A variable stores a value."
   Incorrect feedback: "A variable is a container that stores data, not a function."
   ```

---

## Question Bank — Computer Science Examples

### Multiple Choice (Python Basics)

```
Question: What is the output of: print(type(42))
A) <class 'string'>
B) <class 'int'>  ← CORRECT
C) <class 'float'>
D) <class 'number'>
Points: 5

Question: Which symbol is used for comments in Python?
A) //
B) /*
C) #  ← CORRECT
D) --
Points: 5
```

### Short Answer (Exact Match)

```
Question: What keyword is used to define a function in Python?
Answer: def
Points: 10
(Add alternative answers: "def", "DEF")
```

### Paragraph (Manual Grade)

```
Question: Explain the difference between a list and a dictionary in Python.
Give one example of each.
Points: 20
(Teacher grades manually — add rubric in description)
```

---

## Assessment Security Settings

### Preventing Cheating

1. **Settings** → **Responses**:
   - ✅ Limit to 1 response
   - ✅ Collect email addresses
   - ✅ Restrict to users in [school domain]

2. **Shuffle questions** (Settings → Presentation → Shuffle question order)

3. **Time limits** — Use Google Forms Timer add-on or set deadline in Classroom

4. For important exams, combine with:
   - Google Meet monitoring (students share screen)
   - Locked browser mode (if using Chromebooks — ChromeOS exam mode)

---

## Connecting Forms to Google Classroom

### Method 1 — Create from Classroom

1. In Classroom → **Classwork** → **+** → **Quiz assignment**
2. A blank Google Form opens automatically
3. Grade points sync back to Gradebook

### Method 2 — Import Existing Form

1. Create assignment → Attach → Google Drive → Select your form
2. Set as **Make a copy for each student** for individual submissions

---

## Analyzing Results

### Response Summary

After students submit:
1. Open the form → **Responses** tab
2. View:
   - **Summary:** Charts for each question (instant class overview)
   - **Question:** See all answers per question
   - **Individual:** See each student's full submission

### Export to Google Sheets

1. Responses → Click **Sheets icon** → **Create new spreadsheet**
2. All responses appear with timestamps
3. Use for:
   - Grade calculations
   - Identifying which questions most students got wrong
   - Tracking performance over time

### Class Performance Analysis (Spreadsheet Formula)

```
After exporting to Sheets:

Average score:
=AVERAGE(B2:B40)

Students who passed (≥60):
=COUNTIF(B2:B40,">=60")

Percentage who passed:
=COUNTIF(B2:B40,">=60")/COUNT(B2:B40)*100
```

---

## Non-Assessment Uses of Google Forms

### Exit Ticket (End of Class Check)

```
Exit Ticket Template:
1. What was the most important thing you learned today? (Paragraph)
2. What is still confusing? (Paragraph)
3. Rate your understanding today: (Linear scale 1-5)
4. Are you ready for tomorrow's class? (Yes/Not yet/Need help)
```

### Student Feedback Form

```
Monthly Feedback Template:
1. What is going well in this class? (Paragraph)
2. What could be improved? (Paragraph)
3. How challenging is the class for you? (Scale: Too easy/Just right/Too hard)
4. What topic would you like more practice with? (Short answer)
```

### Parent Contact Form

```
Parent Inquiry Template:
1. Parent/Guardian Name (Short answer)
2. Student Name (Short answer)
3. Grade & Group (Dropdown: 7A, 7B, 8A, etc.)
4. Type of inquiry (Multiple choice: Academic/Schedule/Technical/Other)
5. Your message (Paragraph)
6. Preferred contact method (Multiple choice: Email/Phone/WhatsApp)
```

---

## Useful Add-ons

| Add-on | Purpose | Free? |
|---|---|---|
| FormLimiter | Auto-close form at a date/time | ✅ |
| Form Timer | Add countdown timer | ✅ |
| Doc Appender | Send responses to Google Doc | ✅ |
| Email Notifications | Alert when form submitted | ✅ |

---

*Guide maintained by Mustapha Ukizuru — mustaphaukizuru.com*
