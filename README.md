# Center Lathe Simulator

A browser-based classroom simulator for practicing basic manual lathe operations in 3D. A teacher hosts a shared room, assigns a target diameter and length to an individual student or the whole class, and monitors live student status. Students then turn and face a virtual workpiece with simplified manual controls before submitting the result.

This is an early, self-contained prototype. It runs from one Node.js server and static browser files and currently has no package manifest, build pipeline, or automated test suite.

## Implemented features

### Classroom workflow

- Teacher login using the hardcoded PIN `1234`
- Six-digit room PIN generation and student room joining
- Student names and generated student IDs
- Target diameter and length assignment to one student or all connected students
- Live `Waiting`, `Working`, `Crashed`, and `Finished` student states
- Socket.IO delivery of room, job, status, and submission events
- Finished-part submission containing the workpiece's sliced radii and job target

### Lathe simulation

- Interactive Three.js 3D scene with orbit and zoom controls
- 50 mm diameter by 100 mm long stock represented as 40 radial slices, each 2.5 mm thick
- Turning and facing modes with nominal maximum pass depths of 0.5 mm and 0.1 mm, respectively
- Digital readout (DRO) for X/Z position, local diameter, depth, mode, spindle state, and tool-tip Z position
- Spindle on/off and visual speed adjustment
- X/Z zeroing, numeric infeed, touch-off, retract, and quick-position controls
- Green target ghost, yellow length stop ring, and optional guide lines
- Cutting sparks, an optional forgiving-cut check, crash detection, and workpiece reset

## How a session works

1. Start the server and open the application.
2. Choose **Teacher Host**, enter `1234`, and host a room.
3. Give students the generated six-digit room PIN.
4. Students enter a name and room PIN, then wait for a job.
5. The teacher enters a target diameter and length and assigns the job to one student or **Assign to ALL Students**.
6. The assigned student is sent to the lathe screen.
7. The student shapes the stock and selects **Finish Part** to submit it to the teacher dashboard.

The server supports one process-wide room. A refresh can reconnect a student using browser session data, but server-side room, student, and work state do not survive a restart.

## Controls

### Keyboard and camera

| Input | Action |
| --- | --- |
| `Left Arrow` | Move the carriage toward the chuck |
| `Right Arrow` | Move the carriage away from the chuck |
| `Up Arrow` | Move the cross-slide in toward the workpiece |
| `Down Arrow` | Move the cross-slide out/retract |
| Mouse drag | Orbit the camera |
| Mouse wheel | Zoom the camera |

Arrow keys work when focus is not inside an input field.

### On-screen controls

- **Spindle** toggles the simulated spindle.
- **Turning** and **Facing** select their respective cutting limits.
- **Zero X / Zero Z** establish local DRO references.
- **Infeed** moves toward the workpiece by a positive amount from X zero.
- **Touch Off** moves close to the stock surface for X setup.
- **Facing Pos.**, **Go to Facing**, **Go to Turning**, and **Go to Stop** provide preset tool positions.
- **Retract Tool** moves away from the workpiece before Z movement.
- **Reset Workpiece** restores the original stock geometry.
- The settings panel can show or hide targets and guides, adjust displayed RPM, override target Z, and toggle the forgiving cut check.

The intended sequence shown in the interface is to face the front, turn to the assigned diameter, and stop at the indicated target length. Retract before changing Z to avoid an unintended groove or crash.

## Tech stack

- Node.js, Express, and Socket.IO on the server
- Browser HTML, CSS, and JavaScript on the frontend
- Three.js 0.160.0 with `OrbitControls`
- Socket.IO's server-provided browser client
- Three.js modules loaded from jsDelivr
- In-memory JavaScript `Map` objects for runtime state

## Requirements

- A current Node.js installation with `npm`
- Browser internet access to load Three.js and OrbitControls from jsDelivr

No supported Node.js or browser version range is declared by the repository.

## Install and run

Because `package.json` is absent, dependencies cannot be installed with the usual manifest-based workflow and there is no npm start script. From the repository root:

```powershell
npm install express socket.io
node server.js
```

Open `http://localhost:3000`. The server listens on fixed port 3000.

`npm install express socket.io` creates local package metadata and `node_modules`; those generated artifacts are not part of this repository.

## Build

There is no build step. Express serves the files in `public/` directly, and the browser executes the frontend source as-is.

## Project structure

```text
.
??? server.js                  # Express/Socket.IO server and in-memory state
??? database.sqlite            # Present but unused by the current application
??? public/
    ??? index.html             # Teacher/student role selection
    ??? teacher-login.html     # Teacher PIN entry
    ??? teacher-dashboard.html # Room, jobs, and live student dashboard
    ??? student-login.html     # Student name and room PIN entry
    ??? student-waiting.html   # Job waiting room and simulator handoff
    ??? lathe.html             # Three.js simulation and controls
    ??? CSS/style.css          # Shared application styling
```

## Server endpoints

The implemented REST endpoints are:

- `GET /api/students`
- `POST /api/teacher/verify-pin`
- `POST /api/create-room`
- `POST /api/join-room`
- `POST /api/join-pin`

The primary classroom workflow uses Socket.IO events for hosting, joining, job assignment, status changes, crashes, and part submission.

## Testing

There are no automated tests, test configuration, or lint configuration.

Manual smoke test:

1. Run `node server.js`.
2. Open the site in separate teacher and student browser sessions.
3. Host a room, join from the student session, and assign a job.
4. Confirm that the student simulator opens and exercise camera, spindle, movement, cutting, reset, crash, and submission controls.
5. Confirm that job and status changes appear on the teacher dashboard.

## Known limitations

- The hardcoded teacher PIN is insecure authentication.
- Room, student, assignment, and workpiece state are in memory and are lost on server restart.
- Only one shared room is maintained by the process.
- Port 3000 is fixed and is not configurable through environment variables.
- REST and Socket.IO authorization is minimal; this is a local classroom prototype, not a hardened public service.
- The included `database.sqlite` file is not opened or referenced by `server.js`; no persistence is implemented.
- Cutting behavior is simplified and is not a physically accurate machining model or a substitute for equipment training.
- Three.js and OrbitControls require internet access because they are loaded from a CDN.
- There is no package manifest, dependency lockfile, npm start/build script, automated test suite, or lint setup.
- No verified screenshots or public demo/deployment URL are currently supplied.