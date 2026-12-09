# Nmap Network Mapping Simulator

A browser-based simulation that teaches network reconnaissance with Nmap. Run Nmap commands in a simulated terminal against a fictional network, then use what you find to complete a network blueprint.

**[Live demo](TODO-add-link-if-hosted)** | Built with HTML, CSS and JavaScript

<!-- TODO: add a screenshot or GIF of the terminal and blueprint table, e.g. ![Screenshot](screenshot.png) -->

## Why I built it

Nmap is one of the first tools anyone in cybersecurity is expected to use, but practising it normally means setting up a lab or scanning machines you have permission to test. This simulator lets you practise host discovery and port scanning safely in your browser, with nothing to install and nothing real to scan.

## How it works

1. You are dropped into a terminal connected to a simulated network.
2. Run Nmap commands to discover which hosts are live and what services they expose.
3. Fill in the blueprint table with what you find (hosts, IP addresses, open ports and services).
4. Your answers are checked against the simulated network.

## What you practise

- Host discovery: finding which devices are alive on a network
- Port scanning: finding open ports on a host
- Service identification: working out what is running behind each port
- Recording findings in a structured network map

<!-- TODO: edit this list to match exactly which Nmap commands and flags your simulator supports -->

## Supported commands

| Command | What it does |
|---|---|
| `nmap ...` | TODO: list each supported command/flag and what it returns |

## Run it locally

No build step or dependencies are needed.

```bash
git clone https://github.com/Cal800/TODO-repo-name.git
cd TODO-repo-name
```

Then open `index.html` in any modern browser. <!-- TODO: confirm the entry file name -->

## Safety

Everything here is simulated. All IP addresses are fictional, the terminal only understands Nmap, and no real network traffic is ever sent. Nothing in this project scans a real system, and you should only ever run Nmap against networks you own or have written permission to test.

## Tech

- HTML, CSS and JavaScript (no frameworks)
- A simulated terminal and a fictional network defined in code

## Roadmap

- More security tool simulations, each with levels, in the same style, aimed at students starting out in cybersecurity

## Author

**Cal Flood**, 3rd-year Computer Science student at Maynooth University
[LinkedIn](https://www.linkedin.com/in/cal-flood-38323729a/) | [Portfolio](https://www.cflood.com/)
