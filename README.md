# SBT: School Based Test

A web portal for running school exams, practice sessions and performance analysis. Built for schools that test students on lab computers or phones, with teachers drafting questions remotely.

> Status: pilot version. Under testing with a first school.

## What it does

**School administrator**
- School profile, classes, subjects, students and teachers
- Personal, revocable links for each teacher
- Approves papers, schedules exams, opens and closes the exam lab
- Personal exam codes for each student, with a printable code sheet
- Live roll call, new codes, force submit
- Student PINs, result release, topic performance reports with criteria that only the administrator can change
- Per-subject switches for image, fill in the gap and theory questions

**Teachers**
- Draft questions through the term and submit to the administrator
- Objective (A to D), fill in the gap, theory, and image questions or image options
- Topic tags on every question
- Bulk import: paste questions or upload a Word, CSV or text file, check the list, then add. A ready-made Word template is downloadable from the question screen

**Students**
- Enter a personal code in the lab, read the instructions and start the timed exam
- Sign in to a profile with school code, admission number and PIN
- See subjects done and upcoming, exam records, and strengths and weaknesses by topic
- Practice sets with instant feedback, and a JAMB-style estimate out of 400

## Exam features

- Question grid during the exam, with flag for review
- Optional scientific calculator, switched on per subject
- Page-leave limit per exam (warns, counts, then submits automatically)
- Optional provisional score shown after submit, per exam
- Theory marking workflow: objective and fill-in questions are scored automatically. After the exam closes, the school sends the theory answers to the teacher (WhatsApp message with the teacher's link), optionally sharing each student's CBT score. The teacher marks on their link, or prints the answers (print or save as PDF), marks offline and enters the marks, with an optional comment per answer, then sends the marks back. Marks are then locked, and results can only be published after that. The school can reopen marking. The AI features are switched off with one setting, `AI_ON`, in `index.html`
- Student review sheets: after results are published and the exam is closed for everyone, the school can release review sheets. Students open them from their profile (school code, admission number and PIN) to see their answers, the correct answers, the marks and the teacher's comments, and can print them. A student can query a theory mark (up to 5 per exam). The school sees queries on the exam page, and can close a query with a reply, or reopen marking so the teacher can keep or change the mark and reply. Every change is recorded on the query. Then the school publishes again
- Per-lab control: on the exam page, the Labs card opens or closes each lab on its own (students in a lab can only start when their lab is open). The main Open exam button still opens or closes every lab at once. Each lab can have a supervisor link (`#lab-...`) that lets one person open or close that lab, watch its roll call and force submit, and see nothing else. Students on the old per-exam codes are not affected by lab switches until those codes are switched off
- Shop: the platform owner makes packs in Shop manager (practice sets with objective questions, or mock exams with objective, fill-in and theory questions), sets a price, writes payment instructions and publishes. A school sees the pack in Shop, can read sample questions, and orders it, which gives a reference. After payment, the owner taps Mark as paid. The school can then add the pack as a practice set or create a mock exam in its own Exams, for any class, as many times as it likes. Packs belong to the seller, so other sellers can be allowed later
- Layout: the school menu is grouped (Overview, School setup, Exams, More, and Platform for the owner). Dashboard shows tiles, an exam status chart, the upcoming schedule, items needing attention and recent activity. Subjects has its own page. Students has tabs (Students, Add students, Codes and PINs, Departments) with search and a class filter, and each student, subject, class and teacher opens with a Manage button. School profile and school code moved to Settings
- Student exam board: the student profile has a My exams card grouped into Now, Upcoming (with dates), Postponed (with the school's note), Missed, No information yet, and Written (objective, theory and total once results are released, otherwise Awaiting results). On the exam page, What students see lets the school postpone an exam with a note, or hide its date so students see No information yet. A postponed exam cannot be started. Needs `student_exam_board.sql` to be run once in Supabase
- Bulk upload of students and teachers from Word, CSV or pasted text, with a check screen before saving
- Department packs for SS 1 to SS 3: a core pack plus Science, Art, Commerce or custom packs set each student's subjects
- Randomizer: each student gets their own question order and A to D option order, and teachers can add up to 4 alternative versions of any question so neighbours sit different questions. Switches are under Exam rules
- Results: filter by class and subject, download for Excel (CSV), class broadsheet, and print or save as PDF
- Activity log of important school actions, shown under Account
- Security: scores cannot be edited by school administrators, wrong-PIN guessing is limited per device, new PINs have 6 digits
- Allow retake: a recorded, reason-required action (up to 2 per student per exam). The original attempt is archived, never deleted
- Design: cream and purple theme with a light and dark mode switch (remembered on each device), a purple sidebar dashboard for schools, and summary tiles on the Profile tab
- Paper types: after the teacher sends the questions, the admin builds 1 to 4 balanced types (A to D) of any size, then suggests seating across one or more labs so no two neighbours share a type. Students see their type, lab and seat on screen
- Student codes: every student has one 8-character code for all their exams in a term. Entry is school code plus student code. Codes are made, renewed per term, printed as cards, and reset one at a time from the Students tab
- Administrators can extend time, issue 15-minute quick codes, rename or archive classes and subjects, and tick subjects and classes for each teacher

## Who can do what

- **Platform owner (creator):** the only person who can add a school. Adding a school gives it a school code straight away.
- **School administrator:** signs in with the email the owner registered, after setting a password from an invite email. Registers students and teachers, and sets exams.
- **Students:** enter the school code and their personal exam code in the lab, or school code, admission number and PIN for their profile.
- Nobody can register a school on their own. An account with no registered school can do nothing.

## How it is built

- One static page: `index.html`
- Supabase for the database, sign-in and server functions
- Access rules (row-level security) and server functions keep each school's data separate. Answer keys are only used on the server.
- The page contains the project's public key. That key is meant to be public; it does not give access to protected data.

## Run it

Host `index.html` on any static host. For GitHub Pages: Settings, then Pages, then deploy from the `main` branch, root folder.

## License

All rights reserved. See [LICENSE](LICENSE).
