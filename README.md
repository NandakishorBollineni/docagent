# Document Desk

The document side of a freight load: a rate confirmation comes in, a proof of delivery comes back, and the load either gets billed or gets held with the reason on screen.

**Live demo:** https://docagent-gamma.vercel.app

## What it does

- Shows the rate confirmation and the proof of delivery side by side for a load packet.
- Extracts the fields that matter from both: load number, carrier and MC, shipper, consignee, pickup and delivery, equipment, weight, pieces, linehaul, fuel, accessorials, and the receiver signature.
- Checks the POD against the rate confirmation field by field, and flags what does not line up: a missing receiver signature, a POD filed under a different load number, a weight variance, an accessorial that is not documented.
- Blocks billing when a blocking flag is open, and says why.
- On a clean packet it builds the finished load sheet (route, fields, document trail) and the invoice line: linehaul plus fuel, net 30, with the signed POD on file.

Three seeded packets ship with the demo: one clean, one with an unsigned POD, one with a load-number and weight mismatch.

## Walkthrough

[walkthrough.mp4](walkthrough.mp4) - 66 seconds, narrated, recorded against the deployed app.

## How it is built

One static page: HTML, CSS and vanilla JavaScript. No build step, no dependencies, no external calls, no OCR service and no API key. The two documents are seeded text rendered as pages, and extraction and checking are deterministic code in `index.html`.

Open `index.html` directly, or serve the folder with `npx serve .`.

## Demo data

The broker ("Meridian Freight"), the carriers, the shippers and the three packets are seeded demo data. No real rate confirmation or POD is processed, and nothing is connected to a TMS, an accounting system or an OCR vendor.

## Licence

All rights reserved. See [LICENSE](LICENSE).
