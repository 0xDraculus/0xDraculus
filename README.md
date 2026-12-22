# 0xDraculus

I build software that makes it easy to check the numbers. In NVR Watch, you can see which recorders contributed to a storage total. In Hudoor, you can trace an attendance calculation back to the original timestamps.

## Selected projects

| [NVR Watch](https://github.com/0xDraculus/MEUC-NVR-Monitoring) | [Forma Home](https://github.com/0xDraculus/Forma) |
| :--- | :--- |
| [![NVR Watch with simulated storage and equipment status](previews/nvr-watch.png)](previews/nvr-watch.png) | [![Forma Home with a workout plan and exercise library](previews/forma-home.png)](previews/forma-home.png) |
| A dashboard for recorder storage, disk health and camera status. Its simulator shows how missing data and timeouts affect the totals. | A planner with 176 illustrated exercises, Arabic and English search, and optional sync between devices on home Wi-Fi. |
| `Python` `FastAPI` `SQLite` | `TypeScript` `React` `Expo` |

*Select a project name to view its source code or a screenshot to see the full interface with sample data.*

### [Qatrati](https://github.com/0xDraculus/qatrati-app)

A bilingual mobile app for medication and eye drop reminders. It keeps schedules and history on the device, with local notifications and CSV or PDF exports.

### Hudoor · Private project

An Arabic attendance dashboard that keeps raw events separate from shift calculations. Users can review an incomplete day and export the daily details and period summary in a single workbook.

## What the tests cover

- **Monitoring** — A stale reading should never count as current capacity.
- **Attendance** — Importing the same event twice should leave one record.
- **Sync** — Deleting a task on one device should survive another device coming back online.
