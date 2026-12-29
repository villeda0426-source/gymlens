# Trainer progress report: short spec

Status: proposed, not approved for build
Date: December 28, 2026

## Goal

Let a SpotLift user send their trainer a clear one-page summary of recent
training. The trainer needs no account and no app.

We don't yet know that trainers want this. Show a mockup to 5–10 trainers
before building (see "Before building").

## User flow

1. Profile → **Progress report** (signed-in users only).
2. A preview shows the last 4 weeks.
3. Tap **Share**. The phone's share sheet opens with the report as an image, to
   send by text, WhatsApp, email, and so on.

One entry point, one period, one format in version 1.

## What the report shows

| Section | Content | Source |
|---|---|---|
| Header | Display name if set, date range | `profiles` |
| Consistency | Workouts logged, and workouts per week for 4 weeks | `workout_sessions`, `workout_set_logs`, `workout_exercise_completions` |
| New personal bests | Up to 5: exercise, new weight, previous best | `workout_set_logs` |
| Strength trends | Up to 5 most-logged exercises: heaviest set at first and latest visit in the period, with reps | `workout_set_logs` |
| Cardio | Total minutes, only if logged | `workout_cardio_entries` |
| Footer | "Self-reported in SpotLift" | n/a |

Weights use the user's own units. The report is in the app's language, English
or Spanish.

## Counting rules

- **Workout logged:** a workout with at least one completed set, a quick
  completion, or status `completed`. Don't rely on status alone: only the guided
  session sets it, so workouts logged from the table would be missed. Older sets
  with no workout link are grouped by local calendar day.
- **Personal best:** reuse `lib/workoutJournalRules.ts`: heaviest completed
  working set, regardless of reps. A first-ever visit is a starting point, not a
  new best.
- **Assisted exercises:** less assistance is better. Reuse `lib/exerciseLoad.ts`.
- **Trends:** need at least two visits in the period. State the numbers; don't
  claim the user got stronger.
- **Missing data:** hide the section. Never show zero for something not logged.
- **Bests need full history,** not just 4 weeks. Page through results, because
  the existing history query stops at 1,000 rows.

## Do not use the current weekly check-in

`lib/coachWeekService.ts` returns sample data, including a fixed "Week 3" and up
to 3 workouts completed. The report must read real logs and must not reuse that
service.

## Privacy

- Nothing is sent until the user picks a recipient in the share sheet.
- No public link and no server copy, so there is nothing to revoke. Once sent,
  an image cannot be recalled.
- Leave out injuries and limitations, Coach chat, age, email and water intake.
- Analytics record only that the report was opened and that the share sheet
  opened. No exercises, weights or recipient. We can't confirm it was sent.

## Why an image, not a PDF or link

The app already has `react-native-view-shot` and `expo-sharing`, so an image
needs no new native package. A PDF would add one. A live link needs a server
page, access control and expiry. Revisit both if trainers ask.

## Edge cases

- No workouts in the period: explain what will appear and link to the plan. No
  Share button.
- Offline or failed load: show an error and retry, never a partial report.
- Sets still waiting to save: tell the user the report may be missing them.
- Long exercise names and large text must not be cut off in the image.

## Out of scope

Trainer accounts, trainer dashboard, messaging, scheduled sending, body
measurements, progress photos, Apple Health, custom date ranges, PDF, CSV.

## Done when

- Every number matches the saved logs for a test account with guided, table,
  quick-completed and assisted exercises, in both kg and lbs.
- The counting rules have unit tests.
- The image is readable in a text message on iPhone, in English and Spanish.
- Empty, offline and unsaved-set states are checked on a device.

## Before building

Show 5–10 trainers a mockup with made-up data and ask:

1. What would you do with this before the next session?
2. What is missing, and what would you ignore?
3. Would you rather get an image, a PDF, or something else?

Build if most can name a specific use. If most would ignore it, stop.

## Open decisions

| Decision | Recommendation |
|---|---|
| Period | Last 4 weeks |
| Entry point | Profile |
| Free or paid | Free, until we know people use it |
