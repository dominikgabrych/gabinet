# Payroll sheets for a dental clinic

User guide for a payroll system I built for a dental clinic in Wrocław: two Google Sheets with Apps Script that calculate pay for doctors and dental assistants. The clinic manager has worked with it since December 2026.

**Guide (in Polish):** https://dominikgabrych.github.io/gabinet/

All names, amounts and hours in the pictures are made up.

## The problem

Assistants' hours were counted by hand every month. Doctors have different percentages, and lab invoices arrive after the month has ended, so one month often has to stay open while the next one starts.

## What I decided

- **Formulas calculate, scripts only manage.** The manager can click any amount and see where it comes from.
- **Checks before a month is closed.** The script refuses to close a month with a missing formula or a wrongly typed hour.
- **A trial on a copy before every release.** One trial found a bug that over 400 automated tests had missed: closing a month took longer than Google's time limit.

The code is private because it belongs to a real workplace. I built it with Claude Code. The rules, decisions, trials and rollout are mine.
