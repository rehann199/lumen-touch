# Technical Case Study: Lumen Touch

An Android app that plays an animated effect on screen when the phone is unlocked. No source is reproduced; descriptions are deliberately high level.

## 1. Context

We created Lumen Touch, an Android app that plays a small animation from the fingerprint sensor, the face camera or a spot you choose each time you unlock your phone. People choose an effect, adjust its colour and position and test it during setup.

## 2. Requirements that shaped the design

| Area | Requirement |
|---|---|
| Reliability | The effect shows without opening the app |
| Clarity | Each permission is explained |
| Consent | Ads and analytics follow the user's choice |
| Reach | 19 interface languages |


## 3. Architecture

The main parts, from the interface down: React interface; Capacitor bridge; Java overlay; Services. See [ARCHITECTURE.md](ARCHITECTURE.md) for diagrams.

## 4. Key decisions

### Drawing over the system after unlock

A web view cannot react to the phone being unlocked. So a Java foreground component listens for the unlock and draws the overlay, while settings come from the React app. It needs extra permissions and depends on each maker's background limits.

### Permission setup people can finish

Several special permissions in a row lose users. So setup is guided step by step and ends with a test unlock. A longer first run.

### Consent before advertising

Ads and analytics have regional consent rules. So advertising and analytics are gated on the user's consent choice. Some sessions have no personalised ads.

## 5. Technology

| Layer | Technology |
|---|---|
| Interface | React 19, TypeScript, TanStack Router, Vite, Tailwind CSS, Radix |
| Shell | Capacitor |
| Native | Java overlay and unlock listener |
| Services | Play Billing, AdMob, Firebase, Supabase |
| Testing | Vitest and Playwright |
