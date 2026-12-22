# 0xDraculus

**Local-first software** · Python & TypeScript · Arabic and English interfaces

I build dashboards and mobile apps that work with data stored on your own devices. I like making the details behind a result easy to check, whether that means tracing an attendance calculation to a timestamp or seeing which readings went into a storage total.

## Selected projects

| NVR Watch | Forma Home |
| :--- | :--- |
| A monitoring dashboard that flags stale readings and shows which recorders contributed to each total. Includes a simulator for exploring failures. | A planner with 176 illustrated exercises, Arabic and English search, and optional sync between devices on home Wi-Fi. |
| `Python` `FastAPI` `SQLite` | `TypeScript` `React` `Expo` |

### Hudoor

An Arabic attendance dashboard that keeps raw events separate from shift calculations. Users can review an incomplete day and export the daily details and period summary in a single workbook.

### Qatrati

A bilingual mobile app for medication and eye drop reminders. It keeps schedules and history on the device, with local notifications and CSV or PDF exports.

## How I test

- Simulate missing readings, timeouts and device errors before connecting hardware.
- Compare repeated imports with the original records to check for duplicates.
- Test changes from multiple clients to see how offline edits merge after reconnection.
