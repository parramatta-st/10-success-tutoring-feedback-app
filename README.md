
# Lesson Feedback (Next.js, Pages Router)

- Auto-loads Contacts & Curriculum from published CSVs (with runtime env fallback via `/api/public-env`).
- Robust CSV parsing; cache-busted fetches; strand normalization.
- Optional sheet auto-refresh; Contacts Admin (merge/replace/remember link) with search.
- Login: password + tutor selection/typing; cookies are Secure in production, not in local dev.
- Email sending via Nodemailer; adds Year focus, Tutor, sign-off, contact line.
- Student dropdown alphabetized + search; year selection not restricted by student.
- Pronoun-aware templates (see below). Export sent emails (CSV). Mobile-friendly layout.

## Pronouns (Optional)

Add a `pronouns` column to your **Contacts** sheet (or `gender` as fallback). Examples:
- `pronouns`: `she/her`, `he/him`, `they/them` (or custom)
- `gender`: `female` / `male` (used only if `pronouns` is blank)

**Template tokens** (auto‑converted to the student’s pronouns, capitalization supported):
- `{they}`, `{them}`, `{their}`, `{theirs}`, `{themself}`
- `{is_are}`, `{has_have}`, `{does_do}`
- Existing tokens: `{name}`, `{topic}`

Example:
```
Today {name} {is_are} doing really well and {they} {has_have} improved in {topic}. I’m proud of {their} effort.
```
- she/her → `Today Alice is doing… and she has improved… her effort.`
- he/him   → `… he has … his …`
- they/them → `… they are … they have … their …`

## Env vars
See `.env.example`. In development on `http://localhost`, cookies are set without `Secure`; in production (Vercel/HTTPS) they are `Secure`.

## Routes
- `/` app, `/login` login
- `/api/login`, `/api/logout`, `/api/public-env`, `/api/send-feedback`, `/api/health`
