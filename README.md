# aishwarya-lokhande-portfolio

Personal portfolio for **Aishwarya Lokhande** — Software Engineer building fintech backend systems with Java & Spring Boot in Pune, India.

**Live site:** https://aishwaryalokhande-dev.vercel.app

## Stack
- **Next.js 16** (App Router) · **TypeScript** · **Tailwind CSS**
- Fonts: Playfair Display (display) · Epilogue (body) · JetBrains Mono (code)
- Zero env vars required

## Sections
| Section    | Content |
|------------|---------|
| Hero       | Animated role switcher, stat strip, CTAs |
| About      | Engineering philosophy, 4 specialty pillars |
| Experience | Finarkein Analytics + Solve All Solutions (timeline) |
| Projects   | Pariksha (featured) + 3 professional work cards |
| Skills     | 6 skill groups, education and achievements |
| Contact    | Email / LinkedIn + "What I bring" pitch card |

## Local Setup

```bash
git clone https://github.com/Aisha29301/portfolio.git
cd portfolio
npm install
npm run dev
# → http://localhost:3000
```

No environment variables needed.

## Build

```bash
npm run build && npm start
```

## Structure

```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
└── components/
    ├── Navbar.tsx
    ├── Hero.tsx
    ├── About.tsx
    ├── Experience.tsx
    ├── Projects.tsx
    ├── Skills.tsx
    ├── Contact.tsx
    └── Footer.tsx
```
