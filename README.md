# Vibro-acoustic intrusion detection for refrigerated truck bodies

Industrial student project: detect a thief cutting through the insulated sandwich wall of a refrigerated truck by listening to the sound and vibration of the cutting tool, while the refrigeration unit is running.

| | |
|---|---|
| **Dates** | September 2024 – April 2025 (measurement campaign: January 2025) |
| **Course** | Projet d'Application Industrielle (PAi) no. 17, École Centrale de Lyon |
| **Type** | Group project with an industrial partner (refrigerated truck-body manufacturer) |
| **Team** | Arthur Czernichow, Galileo Cofone Polack, Lisa Delabre, Malo Lanfranchini, Paul Lucas, Isidore Mérignac |
| **Supervisors** | David Lenoir, Frédéric Dugas (École Centrale de Lyon) |

> The final report and the measurement data are confidential to the industrial partner and are not published. This page describes the methods and how the project was organised.

## Academic objective

Assess whether an anti-intrusion system for refrigerated semi-trailers is feasible, choose the detection principle, validate it with real measurements, and prepare its industrialisation.

## How the project was organised

```mermaid
flowchart LR
    A["Phase 1 · Sep–Nov<br/>context, state of the art,<br/>requirements, test plan"] --> B["Phase 2 · Jan<br/>measurement campaign<br/>on a real truck"]
    B --> C["Phase 3 · Feb–Apr<br/>signal processing,<br/>detection method,<br/>industrialisation"]
```

1. **Context and requirements.**
   - How intrusions happen: the side wall is cut with a power tool.
   - Risks, and technical constraints: a working acoustic and/or vibration sensor that is waterproof, robust and usable in daily operation.
2. **Technology screening.** Acoustic, vibration, optical and thermal detection were compared. The **vibro-acoustic** approach was chosen: cutting produces sound and vibration signatures that can be told apart from normal transport noise.
3. **Test plan.** A dashboard ordered the experiments:
   - refrigeration unit alone;
   - cutting tool alone;
   - panel cutting with the unit running.
4. **Measurement campaign.** On a loaded truck at the partner's plant:
   - **3 tri-axial accelerometers** and **3 microphones** on the wall, recorded with a multichannel data-acquisition system;
   - cuts with an angle grinder and with a reciprocating saw, at different positions on both side walls.
5. **Signal processing and detection.** Described below.
6. **Complete alarm system.** Sensors, processing unit, alarm logic, and power supply from the refrigeration unit, as the basis for industrialisation.

## Detection method

```mermaid
flowchart TD
    A["Multichannel recording<br/>(accelerometers + microphones)"] --> B["Time–frequency analysis<br/>(spectrogram / waterfall)"]
    B --> C["Band-pass filter<br/>removes the band occupied<br/>by the refrigeration unit"]
    C --> D["Sliding windows of 1 s<br/>RMS amplitude per window"]
    D --> E{"Detection"}
    E --> F["Method 1 · statistical threshold<br/>s = Q3 + k · IQR<br/>(from a reference cut)"]
    E --> G["Method 2 · cross-correlation<br/>with a recorded cutting signature"]
    F --> H["Alarm logic<br/>N consecutive windows above s,<br/>reject events shorter than 2 s"]
    G --> H
    H --> I["Alarm"]
```

- **Pre-processing:** the spectrum of the refrigeration unit alone shows which band it masks. The cutting tools spread their energy above it, so a band-pass filter keeps the useful part.
- **Features:** RMS amplitude on a sliding window, a robust measure of signal energy.
- **Method 1, non-parametric threshold:**
  - The quartiles of a reference cut give the threshold *s = Q3 + k·IQR*. k ≈ 1.5 is the robust default; k = 3 is stricter and gives fewer false alarms.
  - It needs no assumption on the noise distribution and is robust to impulsive noise.
- **Method 2, cross-correlation:** the live signal is correlated with a recorded cutting signature; a strong peak means a similar pattern is present.
- **Avoiding false alarms:** persistence over several consecutive windows, and rejection of short events.

## Code

The processing code is being rewritten from the methods above, as a clean and documented pipeline:

```mermaid
flowchart LR
    L["load recording<br/>(.mat, 12 channels)"] --> S["select channels<br/>accelerometer axes / microphones"]
    S --> P["filter + window + RMS"]
    P --> T["threshold / correlation"]
    T --> V["evaluate: detections,<br/>false alarms, delay"]
```

It will be added to this repository. The original measurements belong to the partner and will not be included.

## Tools

MATLAB · multichannel data acquisition (accelerometers, microphones) · spectral and time–frequency analysis · statistical thresholding · cross-correlation

## Private materials

Some material stays in a private companion repository (`vibroacoustic-intrusion-detection-private`):

```
vibroacoustic-intrusion-detection-private/
├── informe/            final report (confidential to the partner)
├── codigo-original/    first exploration script used during the project
└── test plan spreadsheet
```

The measurement recordings (16 files, about 1.7 GB) are stored offline.

The report and the measurements can only be shared with the authorisation of the industrial partner and of the school. The new code, once finished, can be requested by email: **gcofone@fi.uba.ar**.

## About this repository

Claude (Anthropic's AI assistant) may appear in this repository's contributor list because it was used in 2026 to organize the files and prepare them for GitHub. The project work itself was done by the team listed above.
