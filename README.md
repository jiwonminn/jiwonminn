# Jiwon Min

Software Engineering student (Security specialization) at York University, graduating December 2027. I build across three areas: full-stack software, applied AI/ML, and cybersecurity.

- Seeking **Summer/Fall 2027 internships** in software engineering, AI/ML, or security
- Toronto, Canada · [Portfolio](https://jiwonminn.github.io) · [LinkedIn](https://www.linkedin.com/in/jiwonminn)

## Featured Projects

### [Foresight](https://devpost.com/software/stormos) · IBM Z × UNSA Sheridan Hackathon 2026
Multi-agent emergency response platform that models wildfire-driven infrastructure cascade failures (power, traffic, evacuation routes) in real time and checks every AI recommendation against deterministic fire-spread physics before it reaches responders.
**My role:** Built the React frontend, including the Leaflet map that renders the infrastructure cascade layers, and the OpenStreetMap data-fetch script behind it.
`React` `Leaflet` `OpenStreetMap` · team stack: `Python` `FastAPI` `IBM Granite`

### [EV Charging Scheduler](https://github.com/jiwonminn/YECProgramming2026) · 1st Place, York Engineering Competition 2026 (Programming)
Scheduler for EV chargers in a York campus parkade: decides which car charges where and when to minimize electricity cost, CO2 and unmet energy, without exceeding the building's power cap. Greedy scheduling with multiple priority rules (earliest-deadline-first, spare energy) plus a repair pass, with the best rule picked by score.
**My role:** Built the reporting layer: schedule CSV output, the summary report (electricity cost, CO2, unmet energy, combined score), and the dashboard chart.
`Python` `CSV` `HTML/SVG` · team of 4, qualified for the Ontario Engineering Competition

### [Pumzi](https://github.com/jiwonminn/pumzi)
Offline-first pediatric danger-sign assistant for frontline health workers. A caregiver's description of a sick child, in English or Swahili, is turned into structured signs, checked against the WHO IMCI chart, and passed to the next clinic through an encrypted QR care card. Runs local models (NLLB-200, Qwen2.5) on a laptop or a no-model phrase matcher in the browser.
**My role:** Built the care handoff layer: the result screen, QR care passport with camera and PDF scanning, PIN-protected encounter records, a map of published Nyeri health facilities, and the caregiver SMS handoff, with tests.
`TypeScript` `Next.js` `QR` `MapLibre` `Vitest`

### [Rentin' ToRentino](https://github.com/arya-s101/RentinToRentino) · [Devpost](https://devpost.com/software/rentmaster)
Browser game that walks first-time Toronto renters through spotting scams, comparing costs, reading a lease, and knowing their responsibilities, using City of Toronto, CMHC, and Census data.
**My role:** Built the AI integration and managed the external APIs: Gemini-generated character dialogue (with game code validating the output) and ElevenLabs voice for the host, with a browser-voice fallback. Also came up with the Dominic ToRento host concept.
`TypeScript` `Next.js` `Gemini API` `ElevenLabs`

### [CheckEverything](https://github.com/jiwonminn/checkeverything)
Chrome extension that checks claims in AI-generated and web content against their cited sources, flagging weak citations, bias, and stale information.
**My role:** Solo project. Built the Chrome extension, the FastAPI backend and Google ADK agent pipeline, concurrent source fetching, an evaluation harness for trust scores, and the Docker/Cloud Run deployment.
`Python` `FastAPI` `Gemini` `Google ADK` `Chrome Extension` `Docker` `Cloud Run`

### Fault-Tolerant Active BMS · ENG 4000 Capstone (in progress)
Battery management system for a 4S lithium-ion pack, built by a six-person team.
**My role:** Software engineer on the team. Built the telemetry pipeline and dashboard: serial telemetry parser, FastAPI backend with WebSocket streaming, SQLite logging and history API, React UI with live fault alerts, CSV export, and a firmware integration harness with tests.
`Python` `FastAPI` `WebSockets` `SQLite` `React`

**Other work:** [Life Decision Simulator](https://github.com/jiwonminn/usaii) ([Devpost](https://devpost.com/software/life-decision-simulator-46at2s)) (multi-stage LLM reasoning pipeline, FastAPI) · [FindMyPain](https://github.com/Nityzt/findmypain) ([Devpost](https://devpost.com/software/findmypain)) (voice AI symptom intake with 3D body model) · [UnBurnt](https://devpost.com/software/unburnt-8klzyg) (AI cooking assistant, team lead) · [Gamified Budget App](https://github.com/jiwonminn/EECS2311_FinancialBudgetGamified-App) (Java, JavaFX, PostgreSQL)

## Technical Skills

**Languages:** Python · Java · C/C++ · JavaScript/TypeScript · SQL

**Software & Backend:** FastAPI · React · Next.js · REST APIs · WebSockets · SQLite · PostgreSQL · JavaFX · Maven · Git · Docker · Google Cloud Run

**AI/ML:** LLM APIs (Gemini, OpenAI) · Google ADK agent pipelines · LLM output evaluation · ElevenLabs

**Security:** Kali Linux · Metasploit · Security Onion · pfSense · network traffic analysis (TCP/IP, ARP, ICMP)

## Leadership & Achievements

- **1st Place**, York Engineering Competition 2026 – Programming; qualified for the Ontario Engineering Competition (OEC)
- **Undergraduate Finalist**, USAII Global AI Hackathon 2026
- **Outreach Executive**, WiSE York University (2026–2027)
- **AWS She Builds** mentorship program, completed (Sep–Nov 2026)
- **Volunteer**, Hack the 6ix 2026
- **4th Place** of 16 teams, York Engineering Competition - Consulting (2023)
