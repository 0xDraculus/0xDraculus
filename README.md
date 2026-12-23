# 0xDraculus

Hi 
## Selected projects

| [NVR Watch](https://github.com/0xDraculus/NVR-Monitoring) | [Forma Home](https://github.com/0xDraculus/Forma) |
| :--- | :--- |
| [![NVR Watch with simulated storage and equipment status](previews/nvr-watch.png)](previews/nvr-watch.png) | [![Forma Home with a workout plan and exercise library](previews/forma-home.png)](previews/forma-home.png) |
| A dashboard for recorder storage, disk health and camera status. Its simulator shows how missing data and timeouts affect the totals. | A planner with 176 illustrated exercises, Arabic and English search, and optional sync between devices on home Wi-Fi. |
| `Python` `FastAPI` `SQLite` | `TypeScript` `React` `Expo` |

*Select a project name to view its source code or a screenshot to see the full interface with sample data.*

### [Qatrati](https://github.com/0xDraculus/qatrati-app)

A bilingual mobile app for medication and eye drop reminders. It keeps schedules and history on the device, with local notifications and CSV or PDF exports.

### [Hudoor](https://github.com/0xDraculus/hudoor-attendance)

An Arabic attendance dashboard for ZKTeco terminals. Try the simulator without hardware, trace a late arrival back to the original punches and export daily records and period totals in one Excel workbook.

## What the tests cover

- **Monitoring** — A stale reading should never count as current capacity.
- **Attendance** — Importing the same event twice should leave one record.
- **Sync** — Deleting a task on one device should survive another device coming back online.
