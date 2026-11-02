# Commonplace — first coded MVP

A responsive React + TypeScript starter inspired by the existing Figma prototype. It supports discovery, list creation, article links, read checkmarks, discussion comments, privacy flags, and navigation. **Data is stored only in this browser's localStorage.** There is no authentication, backend, real invitation system, or shared cross-user data yet. Substack links are external; article contents are not scraped.

## Run locally

Install Node.js 20+ and run:

```bash
npm install
npm run dev
```

Open the localhost URL printed in the terminal (typically http://localhost:5173).

## Next engineering milestone

Connect Supabase Auth and PostgreSQL with tables for profiles, reading_lists, list_members, articles, read_status, comments, and invitations. Replace localStorage with authenticated queries and row-level security policies. Build proper private-list access control before sharing private URLs. Add URL validation to limit article links to Substack-hosted publications.

## Design

The source Figma file remains at https://www.figma.com/design/cEVinI1szCmzncoRpCL4YF/Untitled?node-id=1-2. This starter follows its palette and layout direction but is not a pixel-perfect export.


## Desktop web edition
This edition uses a desktop sidebar and multi-column collection grid at widths above 900px, with responsive navigation on smaller screens.
