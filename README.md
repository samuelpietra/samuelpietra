<div align="center">

# Samuel Pietra

**Senior Full-Stack Product Engineer**

I build products end to end with React, TypeScript and Node.js. Design systems are my specialty.<br>
Belo Horizonte, Brazil (UTC-3).

[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=vercel&logoColor=white)](https://samuelpietra.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/samuelpietra)
[![Email](https://img.shields.io/badge/Email-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)](mailto:samuelpietra@outlook.com)

</div>

---

## Pietra UI

**An open-source React component library.** 46 components on top of Radix Themes, built and published solo.

[Docs](https://pietra-ui.vercel.app) · [npm](https://www.npmjs.com/package/pietra-ui) · [Code](https://github.com/samuelpietra/pietra-ui)

| Part | Built with |
|---|---|
| **Components** | React, strict TypeScript, Radix Themes. Catalog, Combobox and DataTable among them |
| **Docs** | Storybook, with a page per component |
| **Quality** | Vitest, CI on every pull request, npm releases with tsup |
| **AI** | Claude Code skills that scaffold, review and document components |

## How I work with AI agents

I use Claude Code every day, with skills written for each project. I own the design, the review and the final call.

```mermaid
flowchart TD
    A[Issue with a clear done check] --> B[Claude Code with the project's skills]
    B --> C[Review skill, read-only]
    C --> D[Pull request and CI]
    D --> E[Human review]
    E --> F[Merge]
    C -. findings .-> B
    D -. fails .-> B
```

Each skill gets only the tools it needs. The review skill can read files but never edit them, and the scaffolding skill can only run lint, typecheck and tests. You can see them in [Pietra UI](https://github.com/samuelpietra/pietra-ui/tree/main/.claude/skills).

## Selected work

| Domain | What I did |
|---|---|
| **Data analytics SaaS, mTab** | Led a cross-repo Catalog redesign for 1,300+ enterprise customers, including Ford, Netflix and Disney |
| **Data analytics SaaS, mTab** | Opened file uploads to 5,000+ users by replacing an admin-only FTP flow |
| **Car rental, Localiza** | Replaced paper inspections across 32 branches with a mobile-first app, saving about $10K a month |
| **Car rental, Localiza** | Built the front end of a backoffice with 45,000+ active contracts, including Pix and card payments |
| **Mining QA/QC, SimpleLab** | Built React, Node.js and MongoDB features for a platform used by Vale and AngloGold Ashanti |

## Toolbox

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript |
| **Frontend** | React, React Native, Redux Toolkit, TanStack Query, Tailwind CSS, Radix UI, Storybook, Vite |
| **Backend** | Node.js, REST API design, MongoDB |
| **Testing** | Vitest, Jest, React Testing Library |
| **Delivery** | Docker, GitHub Actions, Azure DevOps, npm |
| **AI** | Claude Code with custom skills, subagents and hooks |
