# Requirements — Haunted Fleet Control Room

## Introduction
A Halloween-themed 2.5D control room that visualises an AI agent fleet as a planet office: planets are spaces, seats are ships, satellites and beacons. Built for Kiroween 2026 (Frankenstein category) as a fictional, offline, single-file DEMO.

## Requirements

### 1. Star map scene
The scene SHALL render 8 planets and 43 fictional seats in a 2.5D starfield, each seat selectable, showing its DEMO status (idle, working, asking for help, done) in the detail panel or mobile bottom drawer.

### 2. Sixty-second story
The DEMO SHALL include a 60-second scripted story with 3 story actors that plays on demand, with play / pause / reset controls, an explicit loop option, a progress indicator, and automatic pause when the page becomes hidden.

### 3. Search and log
Users SHALL be able to search seats by codename and read an event log of DEMO events. Search and playback SHALL NOT modify any data outside the page.

### 4. Honesty boundary
Every screen SHALL make clear the DEMO is fully fictional and non-real-time (a persistent DEMO badge). The file SHALL make no network requests and require no backend, database, environment variables or tokens.

### 5. Portability
The DEMO SHALL run by simply opening index.html in a browser, with zero third-party and zero build dependencies.
