# Python SSH Honeypot

A small cybersecurity project I built to learn how honeypots work and practise Python networking. It runs a local TCP service that imitates a simple SSH-style login prompt, records the usernames sent to it, flags repeated attempts, and produces a basic activity dashboard.

This is a learning project, not a real SSH server or a production honeypot.

## What it does

- Listens for connections on `127.0.0.1:2222` by default.
- Handles each client connection in a separate thread.
- Records connection, login-attempt, alert, and disconnect events in JSON Lines format.
- Checks for repeated login activity within a time window.
- Summarises recorded events and plots basic charts with Matplotlib.

The current prototype records submitted usernames only. It does not request or store passwords, authenticate users, execute commands, or provide an interactive shell.

## How the detection works

The prototype currently has two simple rules:

- **Rapid attempts:** flag a source IP when it makes three login attempts within 60 seconds.
- **Repeated username:** flag a source IP when the same username is submitted three times within that window.

These are deliberately basic demonstration rules. They show how event data can be collected and inspected; they should not be treated as a reliable way to identify real attacks.

## Project status

This repository is being built in stages. The first local prototype and manual tests have been run on Windows using Python. The code still needs to be reorganised, tested automatically, and documented more fully before it should be considered a finished portfolio project.

Planned work:

- Split the server, event logging, detection, and analytics into separate modules.
- Add automated tests for the detection rules and connection handling.
- Improve dashboard labels and alert summaries.
- Add setup instructions and example data that contains no personal or real-world activity.

## Safety and scope

The server binds to `127.0.0.1`, so it is intended for testing on the same computer. Keep it local unless you have deliberately set up an isolated lab and understand the risks of exposing a service.

The service uses TCP sockets and an SSH-inspired prompt. It does **not** implement the SSH protocol. Do not use it to collect real credentials or expose it to the public internet.

Before publishing logs, use synthetic test data only. Do not commit passwords, tokens, personal information, or unredacted activity logs.

## Current tools

- Python (standard library for sockets, threading, JSON and timestamps)
- Matplotlib for charts
- PowerShell and Visual Studio Code on Windows

## Running the current prototype

The development version is still being reorganised. The run instructions will be updated once the final folder structure and dependencies have been settled.
