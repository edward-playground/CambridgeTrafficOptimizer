# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cambridge Traffic Optimizer is a single-file interactive demo showcasing AI-powered urban mobility for Cambridge. It is a pure HTML/CSS/JavaScript application with no external dependencies, no build system, and no backend.

The entire application lives in `index.html` (~62KB) containing all HTML, CSS, and JavaScript inline.

## Running the Application

Open `index.html` directly in a browser, or use VS Code Live Server (configured on port 5501 in `.vscode/settings.json`).

There is no build step, no package manager, no test framework, and no linter configured.

## Architecture

### Single-Page Application Structure

Navigation sections accessed via anchor links: `#dashboard`, `#features`, `#planner`, `#simulation`, `#ecosystem`. Smooth scrolling with IntersectionObserver-triggered animations.

### Canvas Visualizations (4 concurrent)

All visualizations are custom-drawn using Canvas 2D API with `requestAnimationFrame` loops — no charting libraries:

1. **Particle background** — 60 animated particles with proximity connection lines
2. **Hero canvas** (`#heroCanvas`) — Road network with animated vehicle flow
3. **Map canvas** (`#mapCanvas`) — 16 real Cambridge locations (Station, Science Park, Addenbrooke's, etc.) with road network and moving vehicles
4. **Simulation canvas** (`#simCanvas`) — Dual side-by-side comparison of traditional vs AI-optimized traffic networks using a `SimNetwork` class with grid-based road graphs, dynamic congestion coloring, and vehicle lifecycle management
5. **Traffic flow chart** (`#flowChart`) — Line/area chart comparing traditional vs AI routing efficiency with day/week/month views

### Route Planner

`generateRoutes(from, to)` procedurally generates 3-4 multi-modal route options based on user preferences (cycling, bus, AV shuttle, walking, park & ride, e-scooter) and time/eco-priority sliders. Routes include travel time and CO₂ impact scores. `findPath(from, to, variant)` handles pathfinding on the map graph.

### Live Dashboard

`setInterval` (3s) simulates real-time data feeds by updating vehicle counts, cyclist numbers, bus punctuality, and AI decision rates with randomized variance.

### Toast Notification System

`showToast(icon, title, text)` displays non-intrusive notifications that auto-fade after 4 seconds. Periodic "AI Insights" toasts fire every 12 seconds.

### CSS Design System

- CSS custom properties: `--accent` (#06d6a0 teal), `--surface`, `--card`, `--grad`, etc.
- Secondary colors: `--blue` (#118ab2), `--danger` (#ef476f), `--warning` (#ffd166)
- Gradient: `linear-gradient(135deg, #06d6a0, #118ab2)`
- Keyframe animations: `pulse`, `float`, `slideUp`, `fadeIn`, `shimmer`
- Responsive breakpoints at 900px and 600px

## Key Code Sections in index.html

| Section | Approx Lines | Purpose |
|---------|-------------|---------|
| Particles | 565-597 | Background particle network |
| Hero Canvas | 599-651 | Road network in hero |
| Nav/Scroll | 653-660 | Blur on scroll, scroll animations |
| Counter Animations | 662-694 | Count-up stats |
| Live Dashboard | 696-705 | Simulated live data |
| Traffic Flow Chart | 707-794 | Custom canvas chart |
| Map Canvas | 796-929 | Cambridge map with vehicles |
| Route Planner | 931-1029 | Route optimization |
| Simulation | 1031-1204 | SimNetwork class, traditional vs AI |
| Toast System | 1206-1232 | Notifications and periodic insights |

## Important Patterns

- All data is procedurally generated client-side — there are no API calls or external data sources
- The `SimNetwork` class encapsulates the simulation graph (6x4 nodes, edges with congestion tracking); AI vehicles pick least-congested edges while traditional vehicles pick randomly
- Preference chips use `togglePref(el)` to toggle an `.active` class; the route planner reads active chips to determine available transport modes
- Canvas resize handlers recalculate dimensions on window resize
