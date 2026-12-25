# Ghost Protocol

Explore the same mentorship platform as a student, teacher or sponsor through a React prototype with sample data.

[Run locally](#run-locally) · [Repository layout](#repository-layout)

> **Project status:** Front-end concept with mock data and client-side navigation; no verified backend, AI inference, real mentorship, funding or messaging service.

**Compare the three roles**  
Start with a student looking for guidance, then switch to the teacher and sponsor views. Compare the information each role needs before offering mentorship or funding.

![Illustrative Ghost Protocol workflow: Choose a role: Student / teacher / sponsor → Explore: Profiles & mentorship → Plan: Courses & project ideas → Review: Illustrative impact](docs/portfolio-flow.svg)

<sub>Animated workflow illustration; not a recording or performance result.</sub>

## What the prototype demonstrates

- A mock onboarding flow for student, teacher and sponsor roles.
- Separate interface areas for profiles, mentorship, courses, innovation, funding requests, messaging and impact.
- A career-pathway exploration interface with sample recommendations.
- React state controls navigation and demo profiles.

### Stack

React 18 · TypeScript · Vite · Tailwind CSS · Lucide icons.

## Run locally

```sh
npm install
npm run dev
```

Visit the URL printed by Vite. To check the production build:

```sh
npm run build
npm run lint
```

## Repository layout

- `src/App.tsx` — role selection and screen routing.
- `src/components/` — the individual experience screens.
- `package.json` — dependencies and development scripts.

## Prototype boundary

The source uses mock users and sample content. Mentor profiles, ratings, funding amounts, career statistics and dashboard figures are illustrative placeholders, not actual users or business outcomes. Real authentication, persistence, messaging, payments, verified recommendations and moderation are not established here. No live AI model is demonstrated.

