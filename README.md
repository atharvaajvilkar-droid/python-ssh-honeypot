# Python SSH Honeypot & Threat Monitoring

A beginner-friendly cybersecurity portfolio project that simulates an SSH-style login service on localhost, records connection and login events, detects repeated activity, and visualises security telemetry.

> **Scope and safety:** This is an SSH-inspired TCP simulation, not a real SSH implementation. It is intended for local, controlled testing and binds to `127.0.0.1` by default. It does not authenticate users, collect passwords, execute commands, or expose a service to the public internet.

## Project goals

- Learn Python socket programming and TCP client/server communication.
- Handle multiple test connections using threads.
- Record structured security events as JSON Lines.
- Apply simple, configurable time-window detection rules.
- Analyse events and create a Matplotlib dashboard.
- Add automated tests and document design decisions.

## Planned structure

```text
python-ssh-honeypot/
├── honeypot/              # Server, logging, detection and analytics modules
├── tests/                 # Automated tests
├── data/                  # Sanitised sample events only
├── screenshots/           # Dashboard and test evidence
├── docs/                  # Architecture and design notes
├── run.py
├── requirements.txt
├── .gitignore
└── README.md
```

The structure will be populated incrementally as the implementation is refactored and tested.

## Current status

- [x] Local TCP honeypot prototype
- [x] Concurrent connection handling prototype
- [x] JSON Lines event logging
- [x] Basic time-window detection prototype
- [x] Initial Matplotlib dashboard
- [ ] Modular project architecture
- [ ] Automated unit and integration tests
- [ ] Refined alert lifecycle and configuration
- [ ] Final documentation and screenshots

## Requirements

- Python 3.10 or later (the implementation will be verified against the version used during development)
- Windows, macOS or Linux
- Matplotlib for dashboard generation

## Safety and privacy

Run only in an environment you own or are authorised to test. Keep the service bound to localhost unless you have deliberately designed and secured an isolated lab. Do not commit real credentials, personal data, private IP intelligence, or unredacted logs. The current prototype records usernames only and should use synthetic test data in the public repository.

## Development

Setup and run instructions will be added after the code has been reorganised into modules and dependencies have been verified.

## Learning outcomes

This project demonstrates introductory Python networking, concurrency, structured logging, rule-based detection, data analysis, visualisation, and software testing. It is a learning prototype, not a production security product.
