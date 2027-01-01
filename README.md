# Center Lathe Simulator

A browser-based classroom prototype for practicing the basic workflow of a manual center lathe. A teacher can host a room, assign a target diameter and length to a student or the whole class, and monitor live student states while each student shapes a simplified 3D workpiece.

The project is intentionally small: one Node.js server serves the static frontend and coordinates classroom events through Socket.IO. This is a teaching simulation, not a physically accurate machining model or a substitute for hands-on equipment training.

## Implemented features

### Classroom workflow

- Teacher hosting protected by the hardcoded PIN `1234`
- One process-wide classroom room with a generated six-digit room PIN
- Student name entry and generated student IDs
- Target diameter and length assignment to one student or all connected students
- Live `Waiting`, `Working`, `Crashed`, and `Finished` status events
- Student reconnect support while the browser tab retains its `sessionStorage`
- Finished-part submission containing the workpiece's 40 slice radii

### Lathe simulator

- Interactive Three.js scene with orbit and zoom controls
- A 50 mm diameter by 100 mm long workpiece represented by 40 radial slices
- Turning and facing modes with nominal depth limits of 0.5 mm and 0.1 mm per pass
- Digital readouts for X/Z position, local diameter, pass depth, mode, spindle state, and tool-tip Z position
- Spindle on/off control and adjustable visual RPM
- X/Z zeroing, numeric infeed, touch-off, retract, reset, and quick-position controls
- Green finished-part ghost, yellow length stop, and optional guide lines
- Procedural cutting sparks, simplified overcut detection, crash overlays, and workpiece reset
- Part submission back to the server after machining

## Stack

- **Server:** Node.js, Express, Socket.IO
- **Frontend:** HTML, CSS, and browser JavaScript
- **3D:** Three.js 0.160.0 with `OrbitControls`, loaded from jsDelivr
- **Realtime transport:** Socket.IO
- **State:** in-memory JavaScript `Map` objects

There is no package manifest, dependency lockfile, bundler, or build configuration in the repository.

## Run locally

### Requirements

- Node.js with `npm`
- Internet access in the browser for the jsDelivr-hosted Three.js modules

The repository does not declare a supported Node.js version range.

### Install and start

Because dependencies are not recorded in `package.json`, install the server dependencies directly:

```bash
npm install express socket.io
node server.js
```

Then open [http://localhost:3000](http://localhost:3000).

The server listens on fixed port `3000`. The install command creates `package.json`, `package-lock.json`, and `node_modules/` locally; these generated files are not currently tracked by this repository.

## Classroom workflow

1. Start the server and open the application.
2. Choose **Teacher Host** and enter `1234`.
3. Share the generated six-digit room PIN with students.
4. Students enter a name and room PIN, then wait for a job.
5. The teacher enters a target diameter and length and assigns the job to one student or **Assign to ALL Students**.
6. Assigned students are sent to the lathe simulator.
7. A student shapes the stock and selects **Finish Part** to submit the measured slice radii and update the dashboard status to `Finished`.

## Controls

Arrow-key movement is disabled while an input field has focus.

| Input | Action |
| --- | --- |
| `Left Arrow` | Move the carriage toward the chuck |
| `Right Arrow` | Move the carriage away from the chuck |
| `Up Arrow` | Move the cross-slide inward toward the workpiece |
| `Down Arrow` | Retract the cross-slide |
| Mouse drag | Orbit the camera |
| Mouse wheel | Zoom the camera |

The control panel provides:

- **Spindle** to toggle spindle simulation
- **Turning** and **Facing** to select cutting mode
- **Zero X / Zero Z** to establish local DRO references
- **Infeed** to move inward by a positive amount from X zero
- **Touch Off Ø** to move near the stock surface for X setup
- **Facing Pos.**, **Go to Facing**, **Go to Turning**, and **Go to Stop** for preset positions
- **Retract Tool** before Z movement
- **Reset Workpiece** to restore the original stock geometry
- **Finish Part** to submit the current slice radii

The settings panel can show or hide target visuals, enable stock/centre/length guide lines, adjust displayed RPM, and manually override target Z. It also exposes a **Forgiving cut check** checkbox, although that setting is not currently used by the cutting decision logic.

## Project structure

```text
.
|-- server.js
|   `-- Express server, Socket.IO events, and in-memory classroom state
|-- database.sqlite
|   `-- Present but not used by the application
`-- public/
    |-- index.html
    |-- teacher-login.html
    |-- teacher-dashboard.html
    |-- student-login.html
    |-- student-waiting.html
    |-- lathe.html
    `-- CSS/
        `-- style.css
```

Express serves `public/` directly; there is no compilation or build step.

## HTTP and realtime interfaces

The implemented compatibility REST endpoints are:

- `GET /api/students`
- `POST /api/teacher/verify-pin`
- `POST /api/create-room`
- `POST /api/join-room`
- `POST /api/join-pin`

The classroom UI primarily uses Socket.IO events for hosting, joining, job assignment, live status, crashes, and submission.

## Testing

There is no automated test suite, lint configuration, or CI configuration. A representative manual smoke test is:

1. Run `node server.js`.
2. Open the application in separate teacher and student browser sessions.
3. Host a room, join from the student session, and assign a job.
4. Exercise orbit/zoom, spindle, zeroing, infeed, quick positioning, cutting, reset, and crash behavior.
5. Confirm that job and status events reach the other browser and that **Finish Part** changes the student status to `Finished`.

## Known limitations

- The teacher PIN is hardcoded and is not secure authentication.
- Room, student, assignment, and workpiece state exist only in memory and are lost when the server restarts.
- The server maintains one shared room per process.
- Port `3000` is fixed and cannot be configured through an environment variable.
- REST and Socket.IO authorization is minimal; the application is a local prototype, not a hardened multi-tenant service.
- The teacher dashboard displays status updates but does not display or grade submitted slice radii.
- `database.sqlite` is not opened or referenced by the server; no persistence is implemented.
- The cutting model is intentionally simplified and does not simulate real tool geometry, feeds, speeds, machine dynamics, or material behavior.
- The forgiving-cut checkbox is currently a UI-only setting and does not change cutting logic.
- Three.js and `OrbitControls` require network access because they are loaded from a CDN.
- There is no declared dependency version manifest, automated test suite, lint setup, build script, public demo, or deployment configuration.

## Repository

- [alihbusta-ux/lathe-machine-sim](https://github.com/alihbusta-ux/lathe-machine-sim)
