# VIIT Smart Gate Pass Management System

A mobile-first, web-based gate pass management system designed to digitize student leave requests, faculty approvals, and campus gate verification at Vignan's Institute of Information Technology (VIIT).

> **Project source:** Prepared from the uploaded *Smart Gate Pass Management System – Full Technical & Entrepreneurship Report*. The report describes the design and prototype and includes one annotated gate-scan controller excerpt. It does **not** contain the complete application source code.

## Table of contents

- [Project overview](#project-overview)
- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [User roles and portals](#user-roles-and-portals)
- [Key features](#key-features)
- [Gate pass workflow](#gate-pass-workflow)
- [System architecture](#system-architecture)
- [Technology stack](#technology-stack)
- [Database design](#database-design)
- [Gate scan controller logic](#gate-scan-controller-logic)
- [Security](#security)
- [Performance figures reported](#performance-figures-reported)
- [Limitations and future scope](#limitations-and-future-scope)
- [Project status](#project-status)

## Project overview

The VIIT Smart Gate Pass Management System replaces the traditional paper-based gate pass process with a centralized digital workflow. Students submit requests through a web portal, faculty members approve or reject them, and security staff verify approved passes by scanning a QR code. Administrators can review movement records through a dashboard.

The system follows a **mobile-first** approach so that students and staff can use devices with a modern browser without requiring a dedicated native mobile application.

## Problem statement

The traditional manual process relies on handwritten slips, physical faculty signatures, and security-ledger entries. The project report identifies these issues:

- Delays while students wait for faculty approval.
- Risk of forged or difficult-to-verify paper signatures.
- Congestion at the main gate during busy periods.
- Manual record keeping that is difficult to search and audit.
- Limited real-time visibility of student movement for administrators.

## Objectives

- Build a role-based digital system for students, faculty, security staff, and administrators.
- Digitize the complete gate pass lifecycle: request, approval or rejection, QR activation, exit scan, entry scan, and completion.
- Keep gate verification under three seconds per scan as a project performance target.
- Maintain movement history and support administrative reporting.
- Protect user accounts and role-restricted operations with authentication and authorization.

## User roles and portals

| Role | Portal responsibilities |
|---|---|
| Student | Submit a gate pass request, view its status, and present the active QR pass. |
| Faculty | Review pending requests and approve or reject them. |
| Security | Scan the QR/pass identifier and receive an allow/deny-style verification result. |
| Admin | Manage users/roles and view or filter movement logs. |

## Key features

- Digital gate pass request and approval workflow.
- QR-based gate verification using a smartphone camera.
- State-aware exit and return tracking.
- Role-based access for student, faculty, security, and admin functions.
- Centralized movement records and timestamps.
- Faculty request cards containing student details, attendance percentage, and leave reason, as described in the report.
- Administrative movement-log filters including section, year, and pass type.
- Scanner feedback designed for quick recognition, including large color-coded success/error states and audio cues.
- Scanner duplicate-detection delay (500 ms) described as an anti-jitter measure in the report.

## Gate pass workflow

1. **Request:** The student submits the reason, time window, and pass type.
2. **Review:** The assigned faculty member reviews the request.
3. **Decision:** Faculty approves or rejects the request. Approval enables the student's QR pass.
4. **Exit scan:** Security scans the pass. An approved pass is marked as exited.
5. **Entry scan:** When the student returns, the next valid scan marks the pass as completed.
6. **Record keeping:** The system saves the updated pass state and movement timestamps for later review.

## System architecture

The report describes a decoupled, three-tier architecture:

1. **Client tier:** HTML5, JavaScript, and Tailwind CSS provide responsive browser-based portals.
2. **Application tier:** A Node.js/Express REST API handles authentication, requests, approvals, and state-aware scan processing.
3. **Data tier:** MongoDB Atlas stores users, gate passes, and movement-related records.

The report also describes four application portals: Student, Faculty Approval, Security Scanner, and Global Admin.

## Technology stack

| Area | Technology stated in the report |
|---|---|
| Runtime | Node.js |
| Backend framework | Express.js |
| API style | REST |
| Database | MongoDB Atlas |
| Data modelling | Mongoose (referenced in the report) |
| Authentication | JSON Web Token (JWT) |
| Password security | Bcrypt (stated in the implementation stack) |
| Frontend | HTML5, JavaScript, Tailwind CSS |
| QR scanning | Html5Qrcode |
| Hosting environment | Render Cloud / Linux-based Node.js runtime |
| Testing / load simulation | Artillery.io |
| Development tools | Visual Studio Code, REST Client, MongoDB Compass |

## Database design

The report describes a one-to-many relationship between `Users` and `GatePasses`.

### User

The illustrated ERD on page 16 shows these fields:

- `User_ID` – primary key
- `Name`
- `Email` – unique
- `Role`
- `Password` – stored as a hash

### GatePass

The illustrated ERD on page 16 shows these fields:

- `Pass_ID` – primary key
- `StudentID` – student reference
- `FacultyID` – faculty reference
- `Status`
- `TimeWindow`
- `CreatedAt`

The controller excerpt also refers to `exitScanned` and `entryScanned` flags. These appear in the scan logic, although they are not shown in the ERD field list.

## Gate scan controller logic

The following is the gate-scan controller excerpt reproduced from the project report (pages 16–17). It shows the state transition from approved to exited, and then from exited to completed.

```javascript
// High-Speed Verification Handler

exports.processPassScan = async (req, res) => {
  try {
    const { passId, actionType } = req.body;

    const gatePass = await GatePass.findById(passId).populate('student');

    if (gatePass.status === 'approved' && !gatePass.exitScanned) {
      gatePass.status = 'exited';
      gatePass.exitScanned = true;
    } else if (gatePass.status === 'exited' && !gatePass.entryScanned) {
      gatePass.status = 'completed';
      gatePass.entryScanned = true;
    }

    await gatePass.save();

    res.status(200).json({
      success: true,
      student: gatePass.student.name
    });
  } catch (err) {
    res.status(500).json({ msg: "Error" });
  }
};
```

### State transition summary

| Current state | Condition | New state |
|---|---|---|
| `approved` | `exitScanned` is false | `exited` |
| `exited` | `entryScanned` is false | `completed` |

**Important implementation note:** This is the report's illustrative excerpt, not a complete production-ready controller. Before using it in a live system, add validation for a missing/invalid `passId`, handle a pass that is not found, reject invalid or repeated state transitions, verify that the authenticated user is permitted to perform the scan, and return appropriate error/status messages. The `actionType` value is read but is not used in this excerpt. Consider atomic database updates or transaction/concurrency controls so two scanners cannot process the same pass simultaneously.

## Security

The report identifies these security measures:

- JWT-based stateless authentication for protected API routes.
- Bcrypt password hashing; passwords should not be stored as plain text.
- Role-based authorization for the different portals.
- QR-based pass verification and centralized movement records.
- Time-stamped records for audit and student-safety review.

The report refers to dynamic, time-bound, salted QR tokens in its design discussion. The code excerpt included in the report does not show QR generation or cryptographic validation, so those details should be implemented and verified in the actual source code rather than assumed from this snippet.

## Performance figures reported

The following figures are reported in the project document. Treat them as **report-stated prototype/simulation results**, not independently verified production measurements.

| Metric | Figure stated in the report |
|---|---:|
| Manual gate processing throughput | 1.5 students/minute |
| Digital gate processing throughput | More than 24 students/minute |
| Wi-Fi verification latency | 85 ms |
| 4G LTE verification latency | 227 ms |
| Load simulation | 500 students requesting passes in a 5-minute window |
| Reported response time for 95% of simulated requests | 85 ms |
| Scanner detection – iPhone 14 | 0.4 s |
| Scanner detection – Redmi Note 10 | 0.8 s |
| Scanner detection – budget tablet | 1.4 s |

## Limitations and future scope

### Limitation stated in the report

- The current prototype requires an active internet connection. Offline QR caching using Service Workers is listed as future work.

### Future scope stated in the report

- Campus geofencing.
- AI-based movement analytics.
- Offline QR caching / Service Worker support.
- Scaling the system for additional gates and institutions.

## Project status

The report identifies the prototype as **Technology Readiness Level (TRL) 6**, described as a prototype demonstrated in a relevant environment.

---

## Suggested repository structure

The report does not provide the complete source tree. If you are organizing the actual project code, a structure like this can help (adapt it to match the files you really have):

```text
smart-gate-pass-management-system/
├── README.md
├── client/
│   ├── student/
│   ├── faculty/
│   ├── security/
│   └── admin/
├── server/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── config/
└── docs/
```

Do not create empty folders just to match this example; keep the repository structure aligned with your implementation.

## Source note

Prepared from the uploaded **VIIT Smart Gate Pass Management System – Full Technical & Entrepreneurship Report** (22 pages). Main technical details are drawn from the abstract and Chapters 1–6, the ERD on page 16, the scan-controller excerpt on pages 16–17, and the future-scope discussion in Chapter 8.
