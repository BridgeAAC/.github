# BridgeAAC

Communication is a basic human right, not a $300 app.

BridgeAAC is an open-source, offline-first Augmentative and Alternative Communication (AAC) project built so people aren't locked out of speaking by paywalls, subscriptions, or proprietary tablets. Everything we build is 100% free and runs locally on the devices people already own.

Our work has been featured in **The Bakersfield Californian** and on **23ABC News (Kern's Kindness)**, and we're actively building alongside speech-language pathologists, educators, and families. You can read more about our story and coverage at [bridgeaac.org/press](https://bridgeaac.org/press).

## What We Stand For

- **Free, Period:** No upfront fees, no subscriptions, and no locked features.
- **100% Local Privacy:** Your voice, boards, and vocabulary stay on your device. No accounts, no cloud sync required, and no tracking.
- **Runs Everywhere:** Built for iOS, Android, Windows, macOS, Linux, ChromeOS, and the open web.
- **You Own Your Boards:** Native support for Open Board Format (`.obf`, `.obz`), custom `.bridge` packages, and archive-based SQLite exports—so users and SLPs can actually move their boards without getting trapped in one ecosystem.

## Under the Hood

We use modern, offline-first web tech to keep speech fast and cross-platform without needing an internet connection:

- **Core:** TypeScript, Vite, Progressive Web App (PWA) standards, and lightweight native wrappers.
- **Speech Engine:** Multi-tier local synthesis using OS native voices, downloadable Piper VITS neural models (ONNX via OPFS), and a zero-megabyte Web Audio fallback.
- **Storage:** Origin Private File System (OPFS), IndexedDB caching, and in-browser WebAssembly SQLite (`sql.js`).

## Get Involved

BridgeAAC is maintained by independent developers, educators, and contributors who care about accessible communication. Whether you write TypeScript, test on older hardware, or design AAC boards, we'd love your help.

- **Try the App:** [bridgeaac.org](https://bridgeaac.org)
- **Contribute:** Head to our [`core`](https://github.com/BridgeAAC/core) repo to open a PR, help optimize the local speech engine, or expand our board parsers.
- **Report a Bug:** Open an issue for bug reports, device testing notes, or accessibility feedback.

## Nonprofit Status & Support

BridgeAAC is fiscally sponsored by **The Hack Foundation (d.b.a. Hack Club)**, a 501(c)(3) nonprofit (EIN: 81-2908499). Donations are tax-deductible in the U.S. and go directly toward distribution, developer accounts, and keeping BridgeAAC free for everyone.

## Legal, Licensing & Trademark

- **Open Source:** BridgeAAC's code is released under the **MIT License**.
- **Trademark:** **BridgeAAC™** (USPTO Serial No. 50259084) is a pending trademark. While our code is open source under the MIT License, the BridgeAAC name and logo may not be used to imply official endorsement or to distribute misleading forks.
- **Independence:** BridgeAAC is not affiliated with, endorsed by, or sponsored by any commercial AAC hardware or software vendor. File format importers exist strictly for user data portability.
