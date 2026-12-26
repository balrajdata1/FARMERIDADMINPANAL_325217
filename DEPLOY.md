# Admin Panel — GitHub Pages + Firebase (static)

## Deploy
1. Upload this folder to a GitHub repo (e.g. `farmeronlineservice/admin`)
2. Enable GitHub Pages (branch `main` / folder `/` or `/docs`)
3. Site URL example: `https://farmeronlineservice.github.io/admin/`
4. Firebase RTDB rules must allow only authenticated admin operations

## What this static panel includes
- Search **debounce** (fewer re-renders / less UI thrash)
- **Pagination** on retailers, tokens, logs, etc.
- **Skeleton loaders** + **empty states**
- Responsive layout + reduced layout shift
- Client RBAC via admin login role checks already in app

## What needs a real backend (NOT on free static hosting alone)
These cannot run inside a pure HTML/JS GitHub Pages site:
- Redis cache cluster
- Argon2id server-side password hashing (Firebase Auth already hashes passwords server-side)
- SQL databases / SQL injection controls (this stack uses Firebase RTDB, not SQL)
- Horizontal scaling, load balancers, circuit breakers, background job queues
- Secure httpOnly cookies issued by your own server

For those, host a Node/Cloud Functions API in front of Firebase. The static admin can call that API later without rewriting the whole UI.

## Performance tips (Firebase free tier)
- Prefer date-range log fetch (already) instead of full history
- Keep page sizes moderate (10–50)
- Avoid full `users` download loops in custom scripts
- Use RTDB security rules + admin UID allowlist
