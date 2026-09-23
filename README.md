# Student Tutor Dashboard

Frontend for the HCMUT Tutor Support System, a web application built for the
Software Engineering course at Ho Chi Minh City University of Technology by a
7-person team. It provides role-based dashboards and workflows for Students,
Tutors, and the staff offices that administer the tutoring program: ADS
(Academic Development Support), OAA (Office of Academic Affairs), and OSA
(Office of Student Affairs).

## Features

- **Authentication & onboarding**: login flow with a first-login consent
  dialog for students (`ConsentDialog`) that gates access to certain data.
- **Student workflows**: dashboard, tutor search and booking (`TutorsList`),
  session list (`MySessions`), and profile management (`StudentProfile`).
- **Tutor workflows**: dashboard, weekly schedule (`TutorSchedule`), student
  list (`TutorStudents`), session management (`TutorSessions`), and profile
  management (`TutorProfile`).
- **Staff dashboards**: separate dashboards for ADS, OAA, and OSA offices.
- **Messaging**: shared `Messages` component used by both student and tutor
  roles.
- **Navigation**: role-aware top navigation (`Navigation`) with logout.
- **Notifications**: toast notifications via `sonner`.

## Tech Stack

- [React](https://react.dev/) 18 with TypeScript
- [Vite](https://vitejs.dev/) 6 (`@vitejs/plugin-react-swc`) as the build tool
- [Radix UI](https://www.radix-ui.com/) primitives (accordion, dialog,
  dropdown-menu, select, tabs, tooltip, and more) under `src/components/ui`
- [Tailwind](https://tailwindcss.com/)-style utility classes (`clsx`,
  `tailwind-merge`, `class-variance-authority`)
- [React Hook Form](https://react-hook-form.com/) for forms
- [Recharts](https://recharts.org/) for charts
- [Lucide React](https://lucide.dev/) for icons
- [Sonner](https://sonner.emilkowal.ski/) for toast notifications
- Prettier + Husky + lint-staged for formatting on commit

## Setup and Run

```bash
npm install
npm run dev      # start the Vite dev server (http://localhost:3000)
npm run build    # production build to dist/
npm run format   # format the codebase with Prettier
```

The dev server proxies `/api` requests to `http://localhost:8080` (see
`vite.config.ts`), where the backend is expected to run.

## Project Structure

```
src/
├── components/
│   ├── ads/          # ADS office dashboard
│   ├── oaa/           # OAA office dashboard
│   ├── osa/           # OSA office dashboard
│   ├── student/        # Student dashboard, tutor search, sessions, profile
│   ├── tutor/           # Tutor dashboard, schedule, students, sessions, profile
│   ├── ui/            # Reusable Radix-based UI primitives
│   ├── figma/          # Figma-imported assets/components
│   ├── ConsentDialog.tsx
│   ├── LoginPage.tsx
│   ├── Messages.tsx
│   └── Navigation.tsx
├── data/              # Mock data
├── services/           # API client
├── types/              # Shared TypeScript types
├── utils/              # Auth and other utilities
├── styles/             # Global styles
└── App.tsx             # Role-based routing and top-level state
```

## Related Projects

- Backend: [hcmut-tutor-system-backend](https://github.com/powersunray/hcmut-tutor-system-backend)
  (`develop` branch)

## License

MIT License. See [LICENSE](LICENSE) for details.
