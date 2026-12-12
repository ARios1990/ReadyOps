# Project memory

## Product intent & audience

- Web app with user authentication (login required); built on the Bolt Node.js starter with vite-react.
- Uses Supabase for backend/database and auth; manages leads and accounts data.

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- Built with React + Tailwind CSS, lucide-react icons, JSX/hook patterns (per template defaults in `.bolt/prompt`).
- Login flow surfaces network failures as a "failed to fetch" error when the backend is unreachable.

## Decisions, constraints & rationale

- Login failure was caused by the Supabase project being paused (free plan auto-pauses after ~a week of inactivity), not bad credentials; no code changes were needed.
- Supabase free-tier constraint: database pauses on inactivity and must be restored via the Supabase dashboard ("Restore/Resume project"); restore preserves all data.
- Database connection to Supabase is managed via the Supabase panel in Bolt; connection details aren't directly readable from the project. It reconnects automatically once the project is active.
- Mitigation for future pauses: keep the app in regular use or upgrade the Supabase project to a paid plan.

## Open questions & assumptions

- Assumed user account exists in Supabase; not yet verified (pending check if login still fails after restore).
- Whether login works after the database restore completes is unconfirmed.