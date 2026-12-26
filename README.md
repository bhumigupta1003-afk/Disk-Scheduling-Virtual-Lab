# Disk Scheduling Virtual Lab — EEM727

An interactive educational virtual lab for studying and comparing six disk scheduling algorithms: FCFS, SSTF, SCAN, C-SCAN, LOOK and C-LOOK.

## Features

- Enter the cylinder range, initial head position, request queue and initial direction.
- Run the six disk scheduling algorithms and inspect the service order.
- Follow head movement step by step with playback controls.
- View the head-movement graph, disk-track view and movement calculations.
- Compare algorithms using total movement, average movement, estimated service time and estimated throughput.
- Learn through theory, worked examples, a guided walkthrough, pre-test and post-test.

## Run locally

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a browser. For a local development server, use the VS Code Live Server extension and select **Open with Live Server**.

No build step or package installation is required.

## Project files

- `index.html` — page structure and content.
- `style.css` — layout, colours and responsive styling.
- `script.js` — disk scheduling logic, simulation, playback and interactions.

## Algorithms included

1. First Come First Served (FCFS)
2. Shortest Seek Time First (SSTF)
3. SCAN
4. Circular SCAN (C-SCAN)
5. LOOK
6. Circular LOOK (C-LOOK)

## Timing model and scope

The lab provides an educational HDD service-time estimate using configurable linear seek time per cylinder, average rotational latency, transfer time and controller overhead. These are model estimates, not measured hardware performance. The request queue is treated as a fixed batch available at the start. The simulator does not model SSD behaviour, request arrivals during execution, caching, detailed platter geometry or controller firmware. Circular return/jump movement is counted according to the convention explained inside the lab.

## Course

EEM727 — Operating Systems
