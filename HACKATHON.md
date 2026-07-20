# OpenAI Build Week 2026

## Entry at a glance

- Project: aurorA VTOL
- Event: [OpenAI Build Week](https://openai.devpost.com/)
- Intended track: Developer Tools
- Live project: https://aurora-vtol.com/planner/
- Project site: https://aurora-vtol.com/
- Build window documented here: July 13 at 9:00 AM PT through July 21, 2026 at 5:00 PM PT
- Code review: private engineering repository shared directly with event judges

aurorA is an engineer-facing browser workspace for a 16-fan, 32-vane ring VTOL concept. It combines mission authoring, control-allocation simulation, energy and fault gates, a telemetry-driven Blender vehicle, inspection cameras, preflight evidence, and ArduPilot-oriented exports in one review path.

The current result is a simulation and design-review system. It is not a flight-certified aircraft, validated autopilot, manufacturing package, or claim of flightworthiness.

## What judges can test

1. Open the [engineering planner](https://aurora-vtol.com/planner/). A fresh browser loads, compiles, and starts the built-in demonstration mission automatically.
2. Inspect the default Engineering GLB in the main viewer and Airframe Close-Up. Switch among top, underside, three-quarter, payload, and free views.
3. Observe the 16 fan controls and 32 vane hinges respond to the same compiled simulation frame. The payload camera heads follow the selected yaw-lock and sensor behavior.
4. Move route points or paste exact coordinates, then compile the mission and inspect the Engineering Envelope and Preflight Test Card results.
5. Save the design as a browser-local draft or export the mission artifacts for engineering review.

The fan RPM display is a concept-level thrust-to-RPM visualization and vane movement follows the simulated actuator trace. These behaviors expose assumptions for review; they are not substitutes for measured motor maps, CFD, structural analysis, or flight testing.

## Before Build Week

Aurora was already an active private engineering project before the event. Its pre-event baseline included:

- Python vehicle-control, topology, allocator, actuator-dynamics, power, fault, and mission-simulation modules
- command-line maneuver studies and engineering reports
- trace export, Mission Planner replay, and SITL-oriented bridge workflows
- an earlier browser mission planner and lightweight vehicle visualization

The last pre-event baseline commit was `ac1d303` on June 24, 2026. This existing work is not presented as Build Week output.

## Meaningful Build Week extensions

During the official event period, the project added and integrated:

- an engineering preflight and route-paste workflow with explicit readiness evidence
- resilient map pinning that can recover route endpoints during editing
- a layered in-app planner guide for a dense engineering interface
- a Blender-derived Engineering GLB integrated as the default vehicle
- browser control of 16 named fan rotors, 32 named vane hinges, and four payload-camera heads
- synchronized main and close-up inspection views driven by one simulation frame
- underside and free inspection views for observing fan and vane response
- a browser-local Draft Workspace with recovery, rename, duplicate, import, and export flows
- automatic startup of the built-in mission, including mobile-friendly behavior
- consented Google Analytics with a public privacy explanation
- expanded planner documentation and automated regression coverage

## Codex and GPT-5.6 collaboration

Codex with GPT-5.6 acted as a development collaborator across the Build Week work. It accelerated:

- inspection of the existing Python, JavaScript, Blender, GLB, test, and deployment paths
- procedural Blender refinements and export naming needed for web animation
- integration of rotor, vane, camera, and vehicle transforms with planner telemetry
- planner controls, draft persistence, in-app documentation, and startup behavior
- focused test creation, regression checks, documentation updates, and production verification

The project owner supplied the product direction and made the consequential decisions, including:

- retaining the existing control and simulation architecture as the source of engineering behavior
- requiring one synchronized GLB vehicle rather than separate decorative animations
- rejecting visually detached vanes, actuator links, landing gear, and camera hardware
- choosing engineering realism, inspectability, and conservative claims over spectacle
- setting the public/private repository boundary for safety and intellectual property
- requiring explicit analytics consent and preserving browser-local draft ownership

Codex did not autonomously certify the design, generate empirical validation, or operate hardware. The human owner reviewed the visual and software results and remains responsible for all project claims and future physical validation.

## Dated implementation evidence

The following commits are in the judge-access engineering repository:

| Date (SAST) | Commit | Build Week change |
| --- | --- | --- |
| 2026-07-19 | `85021d8` | Add engineering preflight and route paste workflow |
| 2026-07-19 | `c6a324f` | Add in-app planner guide |
| 2026-07-19 | `1ba6942` | Keep planner guide above map layers |
| 2026-07-19 | `42926e8` | Expand planner guide coverage |
| 2026-07-19 | `00af7dc` | Make map pinning recover route endpoints |
| 2026-07-19 | `7368f06` | Add production engineering GLB vehicle |
| 2026-07-19 | `189417c` | Add browser-local mission draft workspace |
| 2026-07-20 | `b5bd329` | Align planner docs with engineering GLB |
| 2026-07-20 | `0a4018e` | Auto-start planner and add consented analytics |

The commit history is the primary evidence for the pre-existing baseline and event-period extension. Generated assets and vendor files are not used to inflate the implementation claim.

## Verification state

At the documented Build Week state, the private repository test suites reported:

- 195 passing Python backend tests
- 13 passing browser planner tests

The live planner is free to open during judging. Hardware-oriented controls remain locked in the browser; the public experience is intentionally limited to simulation, review, and export.

## Submission privacy

The public repository contains this project record, safety posture, roadmap, and live links. The implementation repository remains private and is supplied directly to authorized event judges. The Codex feedback session identifier and submission media belong in the private Devpost submission fields and are not published here.
