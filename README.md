<div align="center">

<img src="assets/branding/app-icon.png" alt="Lumen Touch app icon" width="110" />

# Lumen Touch: unlock effects for Android

**An Android app we created that plays an animated effect on screen when the phone is unlocked.**

### [Get it on Google Play](https://play.google.com/store/apps/details?id=com.lumentouch.app)

**Android**<br/>
React · TypeScript · Capacitor · Java

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?logo=capacitor&logoColor=white)

<table>
  <tr>
    <td><img src="assets/screenshots/lumen-touch-face-unlock.webp" width="250" alt="Effect picker with face unlock selected" /></td>
    <td><img src="assets/screenshots/lumen-touch-fingerprint.webp" width="250" alt="Effect picker with fingerprint selected and colour choices" /></td>
  </tr>
</table>
<sub>Google Play store graphics.</sub>

</div>

---

## Project at a Glance

|  |  |
|---|---|
| **Project** | Android personalisation app, created by us |
| **Platform** | Android |
| **How it works** | A React interface inside Capacitor, with a Java layer that draws the effect after an unlock |
| **Customisation** | Effect, colour, position and tuning, including a two-screen option for foldables |
| **Guidance** | Guided permission setup with an unlock test |
| **Languages** | 19 interface languages |


## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/screenshots/lumen-touch-face-unlock.webp" width="220" alt="Effect picker with face unlock selected"/><br/><sub><b>Face unlock</b><br/>Emoji burst preview</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-fingerprint.webp" width="220" alt="Effect picker with fingerprint selected and colour choices"/><br/><sub><b>Fingerprint</b><br/>Colour choices</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-effect-emoji.webp" width="220" alt="Emoji burst effect around the front camera"/><br/><sub><b>Emoji burst</b><br/>Full screen</sub></td>
    <td align="center"><img src="assets/screenshots/lumen-touch-effect-laser.webp" width="220" alt="Laser effect around the fingerprint sensor"/><br/><sub><b>Laser bolt</b><br/>At the sensor</sub></td>
  </tr>
</table>

## Key Features

- **Effects.** Laser, bubble, aurora, comet, firework, lightning, nature, party and more.
- **Placement.** At the fingerprint sensor, the camera, both, or anywhere on screen.
- **Setup.** Onboarding explains each permission and tests the result.
- **Shop.** Effects and premium through Google Play billing.
- **Support.** In-app contact and bug reporting.

## Engineering Highlights

### Drawing over the system after unlock
- **Problem:** a web view cannot react to the phone being unlocked.
- **Approach:** a Java foreground component listens for the unlock and draws the overlay, while settings come from the React app.
- **Outcome:** the effect appears without the app being open.

### Permission setup people can finish
- **Problem:** several special permissions in a row lose users.
- **Approach:** setup is guided step by step and ends with a test unlock.
- **Outcome:** users see whether it works before they leave setup.

### Consent before advertising
- **Problem:** ads and analytics have regional consent rules.
- **Approach:** advertising and analytics are gated on the user's consent choice.
- **Outcome:** the choice is respected from the first launch.

More: [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md).

## Architecture

<p align="center">
  <img src="assets/diagrams/system-overview.svg" alt="Lumen Touch system overview diagram" width="900" />
</p>

```mermaid
flowchart LR
    UI[React settings] --> BR[Capacitor bridge]
    BR --> CFG[Saved effect settings]
    U[Phone unlocked] --> N[Java listener]
    CFG --> N
    N --> O[Effect overlay]
```

Details: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Technology Stack

| Layer | Technology |
|---|---|
| Interface | React 19, TypeScript, TanStack Router, Vite, Tailwind CSS, Radix |
| Shell | Capacitor |
| Native | Java overlay and unlock listener |
| Services | Play Billing, AdMob, Firebase, Supabase |
| Testing | Vitest and Playwright |


## Documentation

| Read | For |
|---|---|
| [Technical case study](docs/TECHNICAL_CASE_STUDY.md) | End-to-end write-up |
| [Architecture](docs/ARCHITECTURE.md) | Layers, flows and diagrams |
| [Engineering challenges](docs/ENGINEERING_CHALLENGES.md) | Problem, approach, trade-offs, outcome |
| [Product overview](docs/PRODUCT_OVERVIEW.md) | Features and flows |
| [Privacy and source](docs/PRIVACY_AND_SOURCE.md) | What is and is not published |


## Source Code

This repository is a portfolio showcase of project work. It contains no source code; the project's code is private to its owners. See [RIGHTS.md](RIGHTS.md) for usage terms.
