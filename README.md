# StudyHub

An Android app for organizing study groups, built by a team of five for SEG2105 (Introduction to Software Engineering) at the University of Ottawa, Fall 2026.

> The source code lives in the course's private repository, so this repo shows the app and my part of it rather than the code.

## Demo video

[![StudyHub demo video](https://img.youtube.com/vi/aHfeYw0F97g/hqdefault.jpg)](https://youtu.be/aHfeYw0F97g)

[Watch the demo on YouTube](https://youtu.be/aHfeYw0F97g)

## What the app does

- Students create accounts, sign in and keep a profile.
- An administrator manages course categories and courses, and can disable user accounts.
- Students join courses and keep track of their own tasks.
- Students can create study groups for a course, request to join one, and group leaders accept or decline requests up to the group's capacity.

## Screenshots

| Student home | Discover | Course detail |
|---|---|---|
| ![Student home](screenshots/studyhub-student-home.jpg) | ![Discover](screenshots/studyhub-discover.jpg) | ![Course detail](screenshots/studyhub-course-detail.jpg) |

| Create a group | Group detail | Admin home |
|---|---|---|
| ![Create group](screenshots/studyhub-create-group.jpg) | ![Group detail](screenshots/studyhub-group-detail.jpg) | ![Admin home](screenshots/studyhub-admin-home.jpg) |

## My part

- **Sign in flow:** the login, welcome and sign-out screens in the first deliverable.
- **Data layer:** the models and database methods the rest of the app was built on: categories, users (including the disabled flag), courses and tasks, with each student's data kept separate and deletes cascading cleanly.
- **Study groups:** the `study_groups` and `membership_requests` tables and the leader, student and member logic, including a transactional check so a group can't go over capacity.
- **Folder Tabs theme:** the tabbed interface style, done as a bonus.

## Built with

Kotlin · Jetpack Compose · SQLite · Android Studio · Git and GitHub
