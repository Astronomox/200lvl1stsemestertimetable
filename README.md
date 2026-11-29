# 200 Level First Semester Exam Timetable (Data Science, UNILAG)

A single-page exam timetable for B.Sc. Data Science students at the University of Lagos, 2025/2026 first semester. It takes the department's rows out of the general UNILAG exam timetable and shows them as a live countdown board, so you can see at a glance what is next, how long you have, and where to go.

## What it does

- Lists every 200 level Data Science paper for the semester with date, course code, time and venue
- Runs a live countdown to each upcoming exam, updated every second
- Tags each paper as upcoming, today or done based on the current date
- Shows times in 12 hour format and dates in a readable form
- Draws an animated canvas background that resizes with the window
- Works on phones, since most students check it on the way to the hall

## Courses covered

COS 201, CSC 203, DTS 201, DTS 211, ENT 211, MTH 201, MTH 203, MTH 209, STA 223, STA 225 and the general LET paper, with venues across the L, LT, E, S and APC blocks.

## Run it

There is no build step. Open `index.html` in any browser, or serve the folder:

```bash
npx serve .
```

To host it, drop the folder on Vercel, Netlify or GitHub Pages.

## Updating the schedule

All exam data sits in one array inside the `<script>` block of `index.html`. Each entry has a course code, date, start time and venue. Edit or add entries there and the countdown, sorting and status labels update on their own.

## Stack

Plain HTML, CSS and JavaScript. Fonts are Orbitron, Space Mono and Syne from Google Fonts.

## Note

The source of truth is the official UNILAG General Exam Timetable. If a date or venue changes, the official notice wins.

Built by [Abdullahi Oriola](https://github.com/Astronomox).
