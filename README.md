<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app/#/projects"><img src=".github/assets/banner.svg" alt="Sattvam Android" width="100%"></a>
</p>

<p align="center">
  <img src=".github/assets/stack.svg" alt="Kotlin · Jetpack Compose · YOLOv8 · FastAPI · MongoDB" height="36">
</p>

<p align="center">
  <b>Sattvam Android</b> — Native Android client (Kotlin, Jetpack Compose) for Sattvam, a computer-vision assistant that identifies construction waste with YOLOv8 and LLM verification.
  <br><br>
  <a href="https://adityastyn-portfolio.vercel.app"><b>Portfolio</b></a> &nbsp;·&nbsp; <a href="https://github.com/adityastyn"><b>GitHub</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/aditya-satyanarayanan"><b>LinkedIn</b></a>
</p>

---

<!-- body -->
## Overview

**Sattvam** is a construction-waste management assistant. It pairs a **FastAPI** backend on **MongoDB** (YOLOv8 detection, verified by an LLM, ~95% detection accuracy, ~80 ms per-image inference) with this native **Android** client.

This repository holds the Android app: Kotlin, Jetpack Compose and Material 3.

The research behind Sattvam was co-authored and presented at **AITA'26** and accepted for publication by Springer.

## Status

The client is in early development: the project, theme and Compose scaffolding are set up, and the screens are being built out.

## Build

Requirements: Android Studio (latest stable), JDK 17, Android SDK.

```bash
./gradlew assembleDebug          # Windows: gradlew.bat assembleDebug
./gradlew installDebug           # install on a connected device / emulator
```

## Structure

```
app/src/main/java/com/adityasayan/sattvam/
├── MainActivity.kt
└── ui/theme/  (Color.kt · Theme.kt · Type.kt)
```
<!-- /body -->

---

<p align="center">
  <a href="https://adityastyn-portfolio.vercel.app"><img src=".github/assets/footer.svg" alt="Aditya Satyanarayanan · portfolio" width="100%"></a>
</p>
