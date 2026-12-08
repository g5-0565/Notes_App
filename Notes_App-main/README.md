# My Secure Notes

A full-stack personal notes web application built with **React (Vite)** and **Supabase**, deployed on **Vercel**. Users can register, log in securely, and manage their private notes with full create, read, update, and delete (CRUD) support.

**Live Demo:** [CLICK HERE](https://notes-app-psi-roan.vercel.app/)

---

## Features

- **User Authentication:** Sign up with name, email, and password confirmation, plus secure login and logout powered by Supabase Auth.
- **Protected Routes:** Restricts access to the notes dashboard so only authenticated users can view or manage notes.
- **Full Notes CRUD:** Create notes with a title and body, edit existing notes inline, and delete notes with instant UI feedback and toast notifications.
- **SPA Client-Side Routing:** Configured with `vercel.json` rewrites so page refreshes on any route load cleanly without 404 errors.

---

## Tech Stack

- **Frontend:** React, Vite, React Router, CSS
- **Backend & Auth:** Supabase (PostgreSQL Database + Authentication)
- **Deployment:** Vercel

---
