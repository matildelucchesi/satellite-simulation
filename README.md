# TeraFlowSDN — satellite migration laboratory

> University project for the **IoT Laboratory** course.

The program compares two strategies for migrating the TeraFlowSDN controller between LEO satellites, **Hot** and **Cold**, measuring controller downtime, migration duration and traffic continuity. The orbit (two real Starlink planes, 3 lasers per satellite) provides realistic events; the migration is actually executed in a Docker laboratory with TeraFlowSDN 7.0, Mininet/BMv2 and P4Runtime. The application project is in [`teraflow-migration-sim/`](teraflow-migration-sim/); the local console runs on port **18092**.

- **Hot**: the destination is prepared while the source still controls the network; after a short freeze the delta is transferred and authority is handed over.
- **Cold**: the source is stopped, the state is transferred and restored on the destination, then authority is handed over.

## 1. Prerequisites

- **Python 3.13** and PowerShell (Windows path).
- **Docker Desktop with the Linux engine** and Docker Compose.
- The laboratory materials: TeraFlow Docker images with the expected patches, Mininet/P4 images, P4 files and the bundles registered in the manifests (see step 3).

Keep the PC, the Windows session and Docker running throughout an experiment.

```powershell
py -3.13 --version
docker version
docker compose version
```

`docker version` must also show the server.

## 2. Install the Python dependencies (first time only)

```powershell
cd C:\UNIFI-workspaces\satellite-simulation\teraflow-migration-sim
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

All the following commands are run from `teraflow-migration-sim`, with the `.venv` interpreter.

## 3. Check the laboratory materials

Startup uses `--no-build` and **does not build the images**: they must already be present.

```powershell
docker compose --env-file deploy/lab.env -p teraflow -f deploy/stack.yaml config --quiet
docker compose --env-file deploy/lab.env -p teraflow -f deploy/stack.yaml config --images
```

On a new machine follow the [deployment guide](teraflow-migration-sim/docs/teraflow-compose.md). Do not replace bundles or images with generic archives: the program verifies the provenance and checksums of its inputs.

## 4. Prepare the scenario (once)

The scenario is computed offline once and stays frozen with its hashes: regenerate it only if the TLEs, planes, laser parameters or domain change.

```powershell
.\.venv\Scripts\python.exe tools/build_scenario.py
.\.venv\Scripts\python.exe tools/install_scenario.py
```

`build_scenario.py` writes the profile `artifacts/constellation-profiles/starlink-53-463-2x31/`: two adjacent planes of the 53°/463 km shell (31 + 31 satellites), a 24-hour orbital replay, second-by-second laser links, a 16-satellite controller domain (8 + 8) and the catalog of migration events. `install_scenario.py` archives the previous configuration in the profile and installs the new scenario in `config/` and `results/`. On Windows, if the fixture changes, stop Mininet and the P4 proxy first and restart them afterwards (`--resume` completes an interrupted installation, `--refresh` updates a rebuilt profile).

## 5. Start the laboratory and the console

```powershell
.\.venv\Scripts\python.exe tools/lab.py start
```

The command checks Docker, starts the **teraflow** Compose group (SAT-A, SAT-B, Mininet/P4) and waits for the services, then starts the console at **[http://127.0.0.1:18092/](http://127.0.0.1:18092/)** and opens it in the browser. If a job holds the laboratory lock, the stack is left unchanged. Options: `--no-stack` (console only), `--no-browser`; `tools/lab.py status` shows Docker, lock, containers and console. The console is closed with **Ctrl+C**; jobs keep running in the worker.

## 6. Run the experiment

In the console:

1. **Laboratory** is the home page. At the top: the laboratory state, the six components shown as channels with LEDs, and the duration of the last verification and of the last experiment on a timeline in minutes. Below, two separate procedures with the Hot and Cold downtime of their last run: **Run verification** (one Hot and one Cold migration on the first event, about 15 minutes) and **Start experiment** (a warm-up plus 3 replicas of Hot and Cold on each of the 3 events: 19 trials, about 2 hours; the timeline shows the estimate). Explanations and dates are in the *i* info points. During a job the timeline shows the elapsed time, the job panel shows the current phase and the log; **Stop** makes the laboratory safe.
2. **Scenario** shows the two orbital planes with the Earth at the centre and the satellites moving: yellow in sunlight, blue in shadow, purple for the one hosting the controller; each ring's shadow zone and the Earth's night side follow the eclipsed satellites. When a verification or an experiment starts, the console opens this page and the view follows the trial: the orbit stays frozen at T−30 s while the laboratory is being prepared, then advances one orbital second per second; at the trigger the multi-hop path to the destination is highlighted, with a label showing the current phase and the controller downtime, and the side panel lists all phases with their durations. Without a job the page previews the selected event, faster than real time; below are the installed profile and the 3 events; the panel also shows the replica and trial number.
3. **Results** shows, for each event, downtime, duration, lost pings, feasibility with respect to the shadow and the path, Cold − Hot, the measured phases and the downloadable files.

From the command line, with the laboratory running:

```powershell
.\.venv\Scripts\python.exe tools/experiment.py functional --wait
.\.venv\Scripts\python.exe tools/experiment.py compare_events --wait
```

Each event starts 15 minutes before the source satellite enters the shadow. The 3 events cover migrations of different reach: 1 hop on the same plane (62768 → 62760), 5 hops on the same plane (62774 → 62760) and 7 hops to the other plane (60150 → 62768). The controller always stays within its own domain: the destination and the satellites on the path belong to the 16 satellites it governs, as in SDN architectures for constellations, where the controller runs on a satellite of the network it controls. The destination must also stay in sunlight longer than the source. In this constellation each hop towards the satellites that follow along the orbit gives the destination about 3 more minutes of light; the destination must stay in sunlight for at least 10 minutes, with a path that is stable for 15. The orbital clock keeps running during the migration. Only the controller state is migrated: the software is already on board every satellite. The link speed is 1 Gbit/s; each laser link has the propagation delay of its length (about 4–5 ms per in-plane hop), applied both to the service in Mininet and to the state transfer.

**Experiment design.** Hot and Cold for the same event start from the same orbital instant and use the same path; the laboratory is prepared from scratch before every trial. After a warm-up trial (excluded), 3 replicas are run, one after the other across all events; in each pair the Hot/Cold order is drawn at random with a seed recorded in the results. For each event the median and quartiles of downtime and duration are reported, together with the paired Cold − Hot difference with a 95 % bootstrap interval for the median. A failed trial stays missing and the experiment continues; it stops if a laboratory recovery is needed or after 3 consecutive failed trials. Missing measurements stay "not measured".

**Alignment assumption.** Before each attempt the multi-hop path must stay available for 60 consecutive seconds. This is a conservative assumption: lasers between nearby satellites are already pointed and would not require it. It weighs equally on Hot and Cold and does not count towards downtime, but it lengthens the migration duration.

## 7. Where the results are

Relative to `teraflow-migration-sim/`:

- `results/event-comparisons/events-*/`: event experiment (`metadata.json`, `summary.csv`).
- `results/comparisons/compare-*/` and `results/functional-gate.json`: verifications.
- `results/runs/run-*/`: evidence for each migration (inputs, phases, authority, probes, baseline).
- `results/jobs/job-*/`: worker state, events and log.

## 8. Stop, recover and shut down

To stop a job use **Stop** in the console, or:

```powershell
.\.venv\Scripts\python.exe tools/experiment.py jobs
.\.venv\Scripts\python.exe tools/experiment.py stop --job-id job-IDENTIFIER
```

If a job requires recovery (or the worker died with the lock still present) use **Recover laboratory** or:

```powershell
.\.venv\Scripts\python.exe tools/experiment.py recover --wait
```

Do not delete `results/jobs/lab.lock` by hand. To shut down, with no active jobs:

```powershell
.\.venv\Scripts\python.exe tools/lab.py stop
```

## The reference satellite: Starlink

The model takes as reference the structure of the Starlink satellites described by SpaceX on its [Satellite technology](https://starlink.com/it/technology) page (accessed on 7 November 2026). The drawing shows the components that matter for the simulation; positions and proportions are indicative.

![Diagram of the Starlink satellite](teraflow-migration-sim/docs/img/starlink-satellite.svg)

| Component (as stated by SpaceX) | Role in the simulation | Status in the simulator |
| --- | --- | --- |
| **3 space lasers** (optical inter-satellite links, ISL), up to 200 Gbps | Channel for the migration and for multi-hop paths between satellites | Modelled: 2 towards the neighbours on the same plane and 1 towards the other plane, with a 60 s alignment for links that form during the day |
| **5 Ku-band phased array antennas** | Link with user terminals on the ground | Not modelled. Candidates for the future radio variant |
| **3 dual-band Ka/E antennas** | Link with ground stations (gateways) | Not modelled. Candidates for the future radio variant |
| **2 solar arrays + battery** | The satellite is fully operational only in sunlight: the shadow is the event that requires the migration | Modelled as illumination periods from the orbital replay |
| **Argon electric thruster** | Orbit raising, manoeuvres and end-of-life deorbit | Not modelled. The replay uses TLE orbits without manoeuvres |
| **Star tracker and 4 reaction wheels** (one spare) | Attitude and pointing, also needed to align the lasers | Represented only by the alignment time (60 s) |

Assumptions and limits:

- The page states the number of lasers but not how they are assigned: 2 in-plane and 1 towards the adjacent plane is a design assumption.
- The laser range is **not stated**. The 1,700 km and the 60 s alignment are scenario parameters (`config/scenario.json`).
- SpaceX states an altitude of about 550 km; the two chosen planes belong to the 53° shell at about 463 km, derived from the catalog TLEs.
- Orbits are derived from public TLEs, whose accuracy is limited: contacts close to the range limit should be considered uncertain (ESA, *Space Debris Mitigation for CubeSats and Smallsats*, ESA-TECQI-HO-2025-003724, 11/12/2025).
- For the radio variant, the Ka/E and Ku antennas connect the satellite with the Earth: a radio migration would go through a ground station (satellite → gateway → satellite).
- The laboratory runs on a single host with a shared Docker daemon; the multi-hop migration path is modelled, not emulated packet by packet.

## Troubleshooting

- **Docker not reachable:** start Docker Desktop with the Linux engine and wait until `docker version` shows the server.
- **Missing image, bundle or file / wrong checksum:** restore the materials listed in the manifests (step 3).
- **Port 18092 in use:** the console is probably already running.
- **Buttons disabled:** the laboratory is busy with a job, a recovery is needed, or the scenario is not installed.
- **Trial failed during preparation:** read the phase, reason and log in the job (`results/jobs/job-*/`).

## Documentation and local checks

- [Redesign plan and progress](teraflow-migration-sim/docs/piano-riprogettazione-simulatore.md) (Italian)
- [Deployment and Docker images](teraflow-migration-sim/docs/teraflow-compose.md) (Italian)
- [TeraFlow v7 state adapter](teraflow-migration-sim/docs/tfs-v7-state-adapter.md)
- [Technical description](teraflow-migration-sim/README.md) (Italian)

Local tests, from the application folder:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
node --test tests/test_experiment_state.cjs tests/test_orbit_motion.cjs
```

Local tests do not replace the live verification of the laboratory.
