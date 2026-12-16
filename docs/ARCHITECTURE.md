# Architecture

All diagrams are original and conceptual. They describe responsibilities, not production class or file names.

## 1. Layers

```mermaid
flowchart TD
    L0[React interface]
    L1[Capacitor bridge]
    L2[Java overlay]
    L3[Services]
    L0 --> L1 --> L2 --> L3
    L3 --> X0[Android]
    L3 --> X1[Backend]
    L3 --> X2[Firebase]
```

## 2. Main flow

```mermaid
flowchart LR
    UI[React settings] --> BR[Capacitor bridge]
    BR --> CFG[Saved effect settings]
    U[Phone unlocked] --> N[Java listener]
    CFG --> N
    N --> O[Effect overlay]
```

## 3. Responsibilities

| Layer | Responsibility |
|---|---|
| React interface | Onboarding, effects, settings, shop |
| Capacitor bridge | Typed calls between web and native |
| Java overlay | Unlock listener and effect drawing |
| Services | Billing, consent, ads, support |


## 4. Connected systems

| System | Used for |
|---|---|
| Android | Unlock events and overlay, Google Play billing |
| Backend | Support and bug reports |
| Firebase | Analytics, crashes, messaging |
