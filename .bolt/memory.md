# Project memory

## Product intent & audience

- Web app with user authentication (login required); built on the Bolt Node.js starter with vite-react.
- Uses Supabase for backend/database and auth connectivity.

## Brand personality & voice

- Not yet inferred.

## Visual design & UX direction

- Built with React + Tailwind CSS, lucide-react icons, JSX/hook patterns (per template defaults in `.bolt/prompt`).
- Login flow surfaces network failures as a "failed to fetch" error when the backend is unreachable.

## Decisions, constraints & rationale

- Auth is routed through the Supabase backend; unreachable database (not bad credentials) was the cause of a login failure — sign-in requests never reached the server.
- Database connection to Supabase must be managed/re-established via the Supabase panel in Bolt; connection details aren't directly readable from the project.
- User credentials were ruled out as the failure cause; no code changes were needed for that issue.

## Open questions & assumptions

- Assumed user account exists in Supabase; not yet verified (pending check if issue recurs after reconnect).
- Whether login works after the user reconnects the database is unconfirmed.
- No product details (name, purpose beyond login, audience) known yet.