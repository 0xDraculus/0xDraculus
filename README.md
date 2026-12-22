# 0xDraculus

**Local-first software** · Python & TypeScript · Arabic and English interfaces

I build dashboards and mobile apps that work with data stored on your own devices. I like making the details behind a result easy to check, whether that means tracing an attendance calculation to a timestamp or seeing which readings went into a storage total.

## Selected projects

| [NVR Watch](previews/nvr-watch.png) | [Forma Home](previews/forma-home.png) |
| :--- | :--- |
| [![NVR Watch with simulated storage and equipment status](previews/nvr-watch.png)](previews/nvr-watch.png) | [![Forma Home with a workout plan and exercise library](previews/forma-home.png)](previews/forma-home.png) |
| A dashboard for recorder storage, disk health and camera status. Its simulator shows how missing data and timeouts affect the totals. | A planner with 176 illustrated exercises, Arabic and English search, and optional sync between devices on home Wi-Fi. |
| `Python` `FastAPI` `SQLite` | `TypeScript` `React` `Expo` |

*Select either preview to see the full interface with sample data.*

### Hudoor

An Arabic attendance dashboard that keeps raw events separate from shift calculations. Users can review an incomplete day and export the daily details and period summary in a single workbook.

### Qatrati

A bilingual mobile app for medication and eye drop reminders. It keeps schedules and history on the device, with local notifications and CSV or PDF exports.

## What the tests cover

- **Monitoring** — A stale reading should never count as current capacity.
- **Attendance** — Importing the same event twice should leave one record.
- **Sync** — Deleting a task on one device should survive another device coming back online.
