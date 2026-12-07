# SMART RESULT — Student Examination & Result Management Portal

A full-stack academic result processing and transcript management web application developed for **Vasireddy Venkatadri Institute of Technology (VVITU)**, Department of Computer Science and Engineering (AI & ML) — Batch CSM-22 (Section AIML-A), as part of the Semester III Software Engineering coursework.

- **Live Application:** https://smart-student-result.vercel.app
- **Institution:** Vasireddy Venkatadri Institute of Technology (VVITU)
- **Program:** B.Tech — Computer Science and Engineering (AI & ML)

---

## Problem Statement

Traditional semester result processing across college departments relies heavily on disconnected Excel sheets, manual internal/external mark aggregation, and static PDF circulars. This workflow creates three recurring bottlenecks:

1. **Delayed Consolidation:** Compiling internal sessional marks, lab evaluations, and end-semester external scores across multiple faculty members takes days and introduces manual calculation errors.
2. **Lack of Role Separation:** Faculty, Heads of Department, and Examination Cell administrators need distinct permissions—entering marks, auditing pass percentages, and locking published results—rather than sharing raw spreadsheets.
3. **Fragmented Student Access:** Students have to search through bulk PDF lists by roll number instead of viewing a structured, subject-wise grade memo with automated credit and GPA breakdowns.

**SMART RESULT** solves this by centralizing marks entry, grade computation, departmental verification, and student memo generation into a single role-based web portal.

---

## System Architecture

The application follows a three-tier web architecture:

- **Presentation Layer (Frontend):** Built with React, TypeScript, and Tailwind CSS. Uses component-based views for each user role, tabular numeric formatting for marksheets, and responsive layouts across desktop and mobile viewports.
- **Application & Calculation Layer:** Client-side validation rules enforce internal/external mark boundaries, map total scores to university letter grades and grade points, and compute Semester Grade Point Average (SGPA) and Cumulative Grade Point Average (CGPA).
- **Data & Persistence Layer (Backend):** Powered by Supabase (PostgreSQL, Singapore region) handling relational storage, row-level data filtering, and RESTful queries via `@supabase/supabase-js`, deployed continuously on Vercel.

---

## User Roles & Functional Modules

### 1. Authentication & Role Routing
- Unified login interface that validates credentials and routes users directly to their assigned dashboard (`Admin`, `HOD`, `Faculty`, or `Student`).
- Prevents unauthorized cross-role navigation between administrative controls and student views.

### 2. Examination Cell / Admin Console
- Configures academic years, semesters, branch codes, and course credit structures.
- Manages student roll number registries, faculty subject allocations, and global result publication status (`Draft`, `Under Review`, `Published`).

### 3. Head of Department (HOD) Dashboard
- Provides a department-wide overview of Semester III performance, including total appeared students, overall pass percentage, backlog counts, and subject-wise averages.
- Allows the HOD to audit submitted marksheets and approve results before final publication.

### 4. Faculty Marks Entry Portal
- Displays only the subjects assigned to the logged-in faculty member.
- Supports structured entry and editing of Internal Marks, External Marks, and Attendance/Status flags with real-time total and grade previews before submission.

### 5. Student Portal & Digital Grade Memo
- Students log in using their roll number to view published semester results.
- Displays a clean academic memo containing Subject Code, Subject Name, Credits, Internal Marks, External Marks, Total, Letter Grade, Status (`PASS` / `FAIL`), SGPA, and CGPA.
- Formatted for direct browser printing or saving as a clean PDF transcript.

---

## Database Schema Overview

The PostgreSQL database in Supabase is organized into normalized relational tables:

- **`students`:** Stores `roll_number` (Primary Key), `full_name`, `branch`, `section`, `batch`, and `current_semester`.
- **`courses`:** Stores `course_code` (Primary Key), `course_title`, `credits`, `max_internal`, `max_external`, and `semester`.
- **`faculty_allocations`:** Maps `faculty_id` to assigned `course_code` and `section` records.
- **`marks`:** Links `roll_number` and `course_code` with `internal_marks`, `external_marks`, `total_marks`, `grade`, `grade_points`, and `result_status`.
- **`semester_summaries`:** Stores computed `total_credits`, `credits_earned`, `sgpa`, `cgpa`, and `publication_status` per student.

---

## SGPA & CGPA Computation Logic

Grades and GPA metrics are calculated automatically when marks are saved:

1. **Total Score:** $\text{Total} = \text{Internal Marks} + \text{External Marks}$
2. **Letter Grade & Grade Points ($G_i$):** Mapped according to university percentage brackets (`O = 10`, `A+ = 9`, `A = 8`, `B+ = 7`, `B = 6`, `C = 5`, `F = 0`).
3. **SGPA Formula:**
   $$\text{SGPA} = \frac{\sum (C_i \times G_i)}{\sum C_i}$$
   where $C_i$ is the credit weight of subject $i$ and $G_i$ is the grade point secured.
4. **CGPA Formula:** Weighted average of SGPAs across all completed semesters based on total registered credits.

---

## Repository Structure

```text
smart-student-result/
├── README.md
├── docs/                  # Software Engineering PBL Project Report
├── presentation/          # Project Presentation Slides (PPT)
├── src/
│   ├── components/        # Reusable UI cards, tables, modals, and navigation components
│   ├── pages/             # Login, Admin, HOD, Faculty, and Student Memo views
│   ├── lib/               # Supabase client setup and SGPA/CGPA calculation utilities
│   └── types/             # TypeScript interfaces for students, courses, and marks
└── api/                   # SQL schema definitions, seed queries, and endpoint documentation
