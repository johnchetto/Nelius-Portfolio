# Nelius Maina — IT Student Portfolio

A modern, responsive, dark-themed portfolio website for **Nelius Maina**, an Information Technology student at **The Nairobi National Polytechnic**.

---

## ✨ Features

- **Modern IT / Developer Theme** — Dark slate (`#0a0f1c`) with electric cyan (`#00e5ff`) and terminal green (`#00ff88`) accents.
- **Animated Hero Section** — Rotating dotted & cyan circular rings around the profile photo + 3-second looping roles (*IT Student → Web Developer → Software Engineer → IT Support Specialist → Problem Solver*).
- **8-Page Responsive Navigation** — Mobile hamburger menu on phones and tablets.
- **Interactive Projects Page** — Featured Student Management System + project cards with tech stacks and click-to-open Project Details modals.
- **Skills Page** — Animated progress bars for Programming/Web, IT & Systems, and Workflow/Soft Skills, plus a Tools & Technologies tag cloud.
- **Certifications Page** — Academic credentials from The Nairobi National Polytechnic, Gathera Secondary School, and Gathera Primary School.
- **2-Layout CV & Certificate** — Switch between *Modern Split* and *Executive / Classic* layouts and **Save as PDF** (`window.print()`).
- **Return Flow** — `return.html` counts down 2 seconds and redirects back to `index.html`.
- **Gallery** — Filter buttons (*All, Projects, Workspace, Certifications*) + lightbox modal.
- **Direct Contact Actions** — One-click Email (`Neliusmaina59@gmail.com`), WhatsApp (`0112 077 526`), and direct phone call.
- **Custom 404 & Thank You pages**.
- **Consistent Neon Footer** across all main pages.

---

## 📁 Project Structure

| File / Folder | Description |
|---|---|
| `index.html` | Home page with glowing profile ring & looping IT roles |
| `about.html` | Bio and academic background (Nairobi National Polytechnic, Gathera Secondary, Gathera Primary) |
| `projects.html` | Featured Student Management System + interactive project modals |
| `skills.html` | Programming, IT systems, and workflow skills with animated bars |
| `services.html` | IT services offered (web dev, IT support, networking, Python) |
| `certifications.html` | Academic & IT certification cards |
| `gallery.html` | Filterable project/workspace gallery with lightbox |
| `cv.html` | Two-layout printable CV |
| `certificate.html` | Two-layout printable Certificate of Achievement |
| `contact.html` | Direct Email, WhatsApp, and Call cards |
| `return.html` | 2-second redirect bridge back to Home |
| `thankyou.html` | Thank You page |
| `404.html` | Custom 404 error page |
| `images/` | `profile.jpg`, `background.jpg`, `gallery1.jpg`, `gallery2.jpg` |
| `server.py` | Local Python preview server |
| `.gitignore` | Ignores Python & OS junk files |

---

## 🛠️ Tech Stack

- **HTML5** (self-contained pages with internal CSS & JS)
- **CSS3** (Flexbox, Grid, Glassmorphism, SVG animations, `@media print`)
- **JavaScript** (Hamburger menu, looping role text, gallery filter & lightbox, project modals, CV/Certificate layout switch)
- **Font Awesome 6** & **Google Fonts (Poppins, Cinzel, JetBrains Mono)**
- **Python 3** (local server)
- **GitHub Pages / Netlify** (hosting)

---

## 🚀 Run Locally

```bash
python server.py