# Live raffle for a bank's employee event

**Client project, October to December 2026.** Next.js, libSQL (Turso), Vercel, Cloudflare Turnstile. The code and data are private.

## Problem

Employees would register from their phones by typing an employee number. The app then had to draw winners live on a projector.

- Hundreds of phones could share the venue's Wi-Fi, so they would share one public IP address. A normal limit per IP would have locked everyone out.
- Employee numbers can be guessed. Without protection, a script could walk through the range and copy the staff list.
- A repeat winner or a duplicate registration would be a public mistake.

## Decisions

| Decision | Reason |
|---|---|
| Limit only **failed** lookups per IP, with a high ceiling | Correct entries from a crowded room don't count against it |
| Count attempts in the database, not in memory | Serverless instances don't share memory |
| Record the attempt first, then count | A simultaneous burst can't slip under the limit |
| Human check, then a signed pass valid for 10 minutes | Registration can't be scripted directly |
| Register with one atomic insert and unique keys | Two simultaneous requests can't both succeed |
| Freeze and hash the list of eligible people before each draw | Each draw can be audited later |

## Load test

I tested an isolated copy with 2,500 synthetic people, from one computer and one IP address.

| Phase | Failures | Registration p95 |
|---|---|---|
| 600 phones in 60 seconds | 0 | 173 ms |
| 1,880 phones in 5 minutes | 0 | 173 ms |

## At the event

- 969 people registered in four hours, with no duplicates.
- 155 draws in 44 minutes, with 155 different winners.
- The busiest minute had 23 registrations, far below what the load test covered.
