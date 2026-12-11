# Reach2Beach

Static HTML website for Reach2Beach, deployed with Azure Static Web Apps.

## Overview

This project is a simple static website built with plain HTML, CSS, and JavaScript.

- No framework
- Source files live in `/src`
- Hosted on Azure Static Web Apps
- Deployed automatically from GitHub Actions
  - Any push to `main`

## Project structure

```text
.
├── src/
│   ├── index.html
│   ├── styles.css
│   └── script.js
└── .github/
    └── workflows/
        └── azure-static-web-apps.yml
