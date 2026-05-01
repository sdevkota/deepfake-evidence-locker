# Deepfake Evidence Locker

Chain-of-custody manifests for AI media authenticity evidence.

> Version: 1.0.0 | License: MIT | Status: production-oriented v1 foundation

## Problem

People need to preserve media authenticity evidence without overclaiming what any detector can prove.

## What this project solves

A chain-of-custody checker that records capture source, hashes, transformations, detector outputs, reviewer notes, and uncertainty.

Deepfake Evidence Locker ships as a small, dependency-free CLI and library. It validates a domain-specific JSON packet, emits actionable findings, and gives contributors a concrete surface for adding adapters, richer checks, schemas, and integrations.

## Who it is for

Journalists, human-rights groups, newsroom engineers, investigators.

## Quick start

```bash
npm test
npm start -- sample
```

Analyze your own packet:

```bash
deepfake-evidence-locker ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | node src/cli.js
```

## Example packet

```json
{
  "media": {
    "id": "clip-7",
    "sha256": "abc123",
    "capturedAt": "2026-04-30"
  },
  "custody": [
    {
      "holder": "reporter",
      "action": "received"
    }
  ],
  "analysis": {
    "detector": "example",
    "score": 0.72,
    "uncertainty": "medium"
  }
}
```

## Library usage

```js
const { analyze } = require("./src/index.js");

const report = analyze({
  "media": {
    "id": "clip-7",
    "sha256": "abc123",
    "capturedAt": "2026-04-30"
  },
  "custody": [
    {
      "holder": "reporter",
      "action": "received"
    }
  ],
  "analysis": {
    "detector": "example",
    "score": 0.72,
    "uncertainty": "medium"
  }
});
console.log(report.summary);
```

## v1 behavior

- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Suggests next actions and contributor extension points.
- Runs fully offline with no API keys and no network access.

## Contribution map

Good first contributions:

- Add C2PA integration.
- Add secure timestamping.
- Add detector adapters.
- Add evidence packet export.

Larger contributions:

- Add a JSON Schema and compatibility tests.
- Build import/export adapters for popular AI frameworks.
- Add real-world fixtures from public, non-sensitive examples.
- Improve scoring with transparent, documented heuristics.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.

## GitHub Pages

The marketing site lives in `site/index.html`. Enable GitHub Pages from the `site` folder or use the included Pages workflow after publishing.

## Security

This project does not process secrets by default. If you build adapters that touch production systems, keep least privilege, explicit consent, and auditable logs in the design.
