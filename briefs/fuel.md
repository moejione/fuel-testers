# FUEL tester brief

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply. This file adds what is specific to FUEL.

## What FUEL is

FUEL is a personal nutrition and training tracker (food diary, water, supplements, body weight and measurements, workouts, trends) in English and Arabic. It talks to a live server, so what you log is saved for the test account only. It is a dark-themed app with a tab bar: Today, Log, Trends, Workout, Body, and a Profile avatar.

## Signing in

The login form is already filled in with a test account. Just tap **Sign in**. Never type a different username or password, never change the password, and never sign out at the end (sign-out is fine to test in the middle if you can sign back in by tapping Sign in again).

## Go through every area

1. **Today**: calories and macros hero, hydration card (add water, undo), supplements, meals, suggested foods, edit the Today layout.
2. **Log**: search a food, add a portion, quick add, edit and delete an entry, the day picker.
3. **Camera / scan**: open it once, check the layout and permission text, then leave. The emulator has no real camera, so do not try to analyse photos more than once.
4. **Trends**: ranges, charts, the weekly check-in and burn screens.
5. **Workout**: library, routines, start a live session, add sets, the rest timer and its notification, finish and see the summary. Workout import screen too.
6. **Body**: weight, measurements, InBody scans section, range pickers.
7. **Profile**: account, targets, body, general toggles, water presets, Reminders (turn on "On this device" reminders, grant permission, check the status text, open the Android pop-up settings shortcut and the 10-second test), supplements, connections (Apple Health, Hevy, WHOOP; do not connect anything that opens a browser), language switch to Arabic and back.

## What to look hardest at

- Any screen that crashes, freezes, shows a blank area, a spinner that never ends, or an English string on the Arabic side (and the reverse).
- Right-to-left mirroring in Arabic: tab bar, back arrows, charts, number alignment, sheets.
- Text cut off or overlapping at your persona's text size, especially the big numbers on Today and in charts.
- Buttons that do nothing, forms that cannot be submitted, Undo that does not restore the row.
- Notification behaviour after turning on device reminders and after the rest timer in a workout session.
- Dark-theme contrast, tap targets under 44 pt / 48 dp, missing accessibility names.

Report in the report.md format from AGENT_BRIEF.md, most severe first, with screenshot numbers for every issue.
