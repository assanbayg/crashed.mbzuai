# Crashed MBZUAI

A course schedule planner for MBZUAI undergraduate registration, Spring 2027.

Unofficial tool, not affiliated with MBZUAI. Inspired by [crashed.nu](https://github.com/superhooman/crashed.nu).

## What it does

- **Plan:** pick your courses and flip through every timetable without clashes.
- **Register:** a list of your CRNs, each with a backup in case the section is full.

It does not connect to Mangrove or show live seat availability. Plans are saved in your browser.

## Run it

Open `index.html` in a browser. There is no build step.

To host it on GitHub Pages, deploy the `main` branch from the root folder.

## Update the schedule

Sections are in the `RAW` array in `index.html`. The registration dates are in `tick()`, and the first week of classes is in `ics()`.
