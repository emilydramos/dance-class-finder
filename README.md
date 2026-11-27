# Dance Finder
Find local dance classes and see them on a calendar.

## Flow
1. `src/lib/ingest/sources/*` pull class schedules (APIs, scraped pages, CSV)
2. `normalize` + `dedupe` clean them into the `Class` / `Studio` models (prisma/schema.prisma)
3. `src/lib/calendar/recurrence.ts` expands weekly classes into dated events
4. `/calendar` renders events; `/api/calendar/ical` exports a subscribable .ics feed
5. `.github/workflows/nightly-ingest.yml` refreshes data on a schedule
