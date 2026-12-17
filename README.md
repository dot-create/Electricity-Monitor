# Electricity Monitor

**A local-first electricity consumption tracker for homes, small businesses, and multi-meter properties.**

Electricity Monitor replaces scattered notes and spreadsheets with a structured mobile workflow for logging daily energy consumption, tracking usage across meters, and identifying when configured consumption limits are exceeded.

Built with React Native, Expo and TypeScript. Records are stored on the device rather than sent to a remote backend.

![Expo SDK 53](https://img.shields.io/badge/Expo-SDK%2053-20232A?logo=expo&logoColor=white) ![React Native 0.79](https://img.shields.io/badge/React%20Native-0.79-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white) ![Storage](https://img.shields.io/badge/Storage-AsyncStorage-287D67)

[Product overview](#product-overview) · [User workflows](#user-workflows) · [Architecture](#architecture) · [Engineering decisions](#engineering-decisions) · [Getting started](#getting-started) · [Roadmap](#roadmap)

---

## Product overview

Electricity usage is easier to manage when you can compare consumption over time, distinguish individual meters, and notice unexpected increases before the end of the billing month.

The application provides five connected views:

| Screen | Purpose |
| --- | --- |
| **Dashboard** | Overview of current week and month consumption, per-meter usage, and threshold warnings. |
| **Meters** | Create, edit, and remove meter profiles with locations and optional consumption limits. |
| **Readings** | Record the electricity consumed on a specific day, browse history, and make eligible corrections. |
| **Analytics** | Explore 7- or 30-day per-meter trends, monthly statistics, and consumption breakdowns. |
| **Settings** | Configure theme and notification preferences, share data on supported native platforms, or clear local records. |

![Complete electricity monitoring workflow: configure meters, log consumption, validate and save, then inspect dashboard, analytics and limit warnings](assets/portfolio/product-workflow.svg)

> **Scope:** This is a manual consumption-logging application, not a smart-meter integration, automatic electricity billing service, or live hardware-monitoring system. It records daily energy consumed in kWh, not cumulative meter register values.

## User workflows

### 1. Meter setup and daily readings

A user creates a meter profile with a name, location, optional meter identifier, and optional daily and monthly usage thresholds. After setup, recording consumption requires only a meter, a date, and the number of kWh consumed that day.

![Meter setup and daily reading workflow with sample form fields, validation and success or error paths](assets/portfolio/meter-reading-workflow.svg)

The application enforces several business rules at the form and data-management layers:

- Meter names and locations are required; the optional meter identifier accepts alphanumeric characters.
- A meter can have one reading per date; duplicate entries are rejected.
- Consumption values must be between 0 and 10,000 kWh, and future readings are not permitted.
- The reading amount can be edited within seven days of the recorded date. Deletion is a separate action.
- A limit of zero disables that particular threshold.

### 2. Dashboard and consumption analytics

Users can review current-period summaries and compare their usage across registered meters. Analytics combines numeric summaries, a monthly breakdown, the highest-consuming meter, and a line chart for a selected meter.

![Illustrative seven-day consumption chart, example total and daily threshold warning](assets/portfolio/usage-analytics.svg)

**Example:** If a meter has a daily limit of 5.5 kWh and a reading of 6.6 kWh is recorded, the dashboard can display a daily limit warning. The user can dismiss the warning without changing the recorded consumption.

The chart above uses example data, not production meter records or an application screenshot.

| Metric | Current calculation |
| --- | --- |
| Current week and month usage | Sum of applicable recorded daily consumption. |
| Today's consumption | Sum of matching readings for the meter and date. |
| Monthly daily average | Month-to-date consumption divided by elapsed calendar days. |
| Monthly change | Current month-to-date compared with the previous full month for an individual meter. |
| Meter trend | Seven or thirty daily values for one selected meter; missing days are represented as zero. |
| Threshold warnings | Recorded day or month usage exceeds a positive configured limit. |

### 3. Personal settings and data portability

Users can choose light, dark, or system theme and configure notification preferences. On native platforms, the export action prepares a JSON snapshot and opens the operating system's share sheet; on web the current implementation logs the export instead of downloading it.

In-app threshold warnings are implemented. Native notification permission and scheduling helpers exist, but automatic delivery is not yet connected to the reading workflow. JSON import is also a planned user-facing feature rather than a completed restore workflow.

## Architecture

A single client application separates navigation, presentation, business rules, and device-local persistence. There is no server API, database service, user account, or cloud synchronization layer in the current repository.

![System architecture showing Expo Router screens, React hooks, validators, calculation utilities, presentation components and AsyncStorage](assets/portfolio/system-architecture.svg)

### How the layers work together

| Layer | Responsibility |
| --- | --- |
| `app/` | Expo Router tab screens, route layouts, user interaction and screen composition. |
| `components/` | Reusable meter cards, threshold warnings, charts, and interface elements. |
| `hooks/` | Local React state, loading and mutation operations for meters and readings, and theme handling. |
| `utils/` | Storage access, input validation, consumption calculations, and native notification helpers. |
| `types/` | Shared TypeScript interfaces. |
| `assets/` | Application images and documentation illustrations. |

Screen-level hooks read and write records through the storage manager. The UI then derives usage summaries and visualizations from loaded records using the calculation utilities. Views may need to reload or refresh to reflect changes made elsewhere.

### Local data model

| Entity | Key fields | Role |
| --- | --- | --- |
| `Meter` | `id`, `name`, `location`, `meterId?`, `createdDate`, `limits` | Meter identity and daily/monthly thresholds. |
| `Reading` | `id`, `meterId`, `date`, `units`, `timestamp` | Daily consumption entry associated with a meter. |
| `AppSettings` | `theme`, `notifications` | Device-local preferences. |
| `UsageStats` | `currentWeekTotal`, `currentMonthTotal`, `dailyAverage`, `monthlyChange` | Derived usage summaries. |

Meters, readings and settings are persisted as JSON under separate AsyncStorage keys: `@meters`, `@readings` and `@settings`. A reading references the internal meter ID. Usage summaries are derived rather than stored as separate source records.

## Engineering decisions

- **Local-first storage.** Daily records do not require an account, a hosted backend, or a network request. This keeps setup simple and lets the user maintain their own consumption history.
- **Typed domain models.** Meter metadata, dated consumption records, thresholds and preferences have explicit TypeScript structures.
- **Centralized validation.** Shared business rules prevent negative values, future-dated consumption and duplicate meter/date entries in the normal input workflow.
- **Reusable calculation utilities.** Totals, averages, trends and limit comparisons are separated from UI rendering, making the rules easier to test and refine.
- **Cross-platform foundation.** Expo Router provides a common tab navigation structure across Android, iOS and web, with platform-specific handling where necessary.
- **Derived insights.** The dashboard and analytics derive summaries from the underlying readings rather than maintaining duplicated aggregate data.

## Technology stack

| Area | Technology |
| --- | --- |
| Application | Expo SDK 53, React Native 0.79, React 19 |
| Language | TypeScript 5.8 |
| Navigation | Expo Router 5, React Navigation |
| Persistence | AsyncStorage |
| Charts | React Native Chart Kit, React Native SVG |
| Icons | Lucide React Native, Expo vector icons |
| Native notification helpers | Expo Notifications |

## Getting started

### Prerequisites

- Node.js and npm
- An Expo-compatible development device, emulator, or browser

Clone the repository and install the locked dependencies:

```bash
git clone https://github.com/dot-create/Electricity-Monitor.git
cd Electricity-Monitor
npm ci
npm run dev
```

Follow the Expo CLI prompts to open the project on a compatible target. Native notification behavior depends on the platform, permissions, and development build; it should not be inferred from a web preview.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Expo development server. |
| `npm run lint` | Run the configured Expo linter. |
| `npm run build:web` | Export the web build. |

## Project status and verification

**Implemented application foundation:** meter management, manual reading history, consumption summaries, charts, in-app limit warnings, theme preferences, and local persistence.

The README is based on a review of the repository's source code. No runtime, release-build, device-notification, or automated test result is claimed. The existing package scripts include linting and web export but do not define an automated test suite.

## Roadmap

The next engineering priorities are:

- **Data consistency:** introduce shared data state or refresh-on-focus behavior, and ensure meter deletion handles associated readings in line with the UI warning.
- **Calculation correctness:** add coverage for week/month boundaries, time zones, zero or missing readings, strict date/number validation, and consistent period-over-period comparisons.
- **Notification delivery:** connect saved preferences and limit/reminder helpers to the relevant application events; prevent repeat notifications and verify behavior on physical devices.
- **Data portability:** complete validated JSON import and web download; document backup and restore and assess protection for stored data.
- **Release readiness:** add automated tests, update starter app metadata, and validate release builds across target platforms.

Potential product extensions include electricity tariff estimates and optional meter integrations. These are future possibilities, not features of the current application.

---

**Project showcase — Ahmad Raza** · [GitHub profile](https://github.com/dot-create)

*Documentation illustrations are original explanatory graphics, not screenshots of the running application.*
