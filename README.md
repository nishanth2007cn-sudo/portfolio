# Nishanth C — Personal Developer Portfolio

Modern, responsive developer portfolio built with **React**, **TypeScript**, **Vite**, and **Tailwind CSS**.

## Quick Customization Guide

All personal details, links, skills, projects, education, internship entries, and certifications live in a single data file:

- [`src/data/portfolio.ts`](src/data/portfolio.ts)

### 1. Add Your Profile Picture
1. Save your photo in `public/images/profile.jpg` (or `.png` / `.webp`).
2. Update `profileImageUrl` in `src/data/portfolio.ts`:
   ```ts
   profileImageUrl: '/images/profile.jpg',
   ```

### 2. Replace Your Resume PDF
Replace `public/Nishanth_C_Resume.pdf` with your latest resume PDF (keeping the same filename, or updating `resumePdfUrl` in `src/data/portfolio.ts`).

### 3. Add GitHub, LinkedIn & Project Links
Update `portfolioData.social.github.url`, `portfolioData.social.linkedin.url`, and each project's `githubUrl` / `liveDemoUrl` in `src/data/portfolio.ts`.

### 4. Update Skills
In `portfolioData.skills`, set `enabled: true` or `enabled: false` for any technology (for example `React`, `Node.js`, or `MongoDB` if applicable) or add new items directly.

### 5. Connect Contact Form Backend (Optional)
By default, the contact form validates user input and opens a pre-filled `mailto:` draft to `nishanth2007cn@gmail.com` without faking a backend response. To enable direct form submission, set `portfolioData.contactForm.formEndpoint` to a Formspree or Web3Forms endpoint.

### 6. Add Certifications & Internship Documents
- Put certificate images inside `public/images/` and link them via `certificateImageUrl` (in `experience`) or `imageUrl` (in `certifications`).

## Commands

```bash
npm install
npm run dev
npm run build
npm run preview
```
