# rabbit-r1-creation

A Claude Code subagent for building, scaffolding, debugging, and iterating on **Rabbit R1 Creations** — static HTML/CSS/JS web apps that run inside the R1 device's 240×282px WebView.

## When to use

This agent activates automatically when you:
- Ask to "build an R1 creation" or "make a rabbit creation"
- Reference an "R1 app" or the PluginMessageHandler / creations-sdk
- Want to create, modify, or troubleshoot any R1 creation

## What it knows

- R1 device hardware constraints (240×282px viewport, limited CPU/GPU)
- The Creations SDK and all JavaScript hardware integration channels
- Performance patterns for R1 (hardware-accelerated CSS, minimal DOM ops)
- Static-only deployment (no server-side code, no build tools required)

## Tools available

`Read`, `Edit`, `Write`, `Bash`, `Glob`, `Grep`, `WebFetch`
