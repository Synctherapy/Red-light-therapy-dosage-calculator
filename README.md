# 🔴 Red Light Therapy Dosage Calculator (Photobiomodulation Fluence Engine)

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-ef4444?style=flat-square&logo=github)](https://synctherapy.github.io/Red-light-therapy-dosage-calculator/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/Synctherapy/Red-light-therapy-dosage-calculator/pulls)

A scientific, responsive, zero-dependency **Red Light Therapy (RLT) and Photobiomodulation (PBM) Dosage Calculator**. Calculate required session time (minutes/seconds) or total delivered energy fluence ($J/cm^2$) based on device irradiance ($mW/cm^2$) and clinical treatment goals.

👉 **[Launch the Live Calculator](https://synctherapy.github.io/Red-light-therapy-dosage-calculator/)**

---

## ⚡ Features

- ⏱️ **Bidirectional Calculation**:
  - Calculate **Required Treatment Time** from Irradiance & Target Dose ($J/cm^2$).
  - Calculate **Delivered Energy Dose** from Irradiance & Treatment Duration.
- 🎯 **Clinical Condition Presets**:
  - **Skin Health & Collagen Production**: $4.5\ J/cm^2$ (Superficial 630nm / 660nm)
  - **Wound Healing & Scars**: $8.0\ J/cm^2$
  - **Muscle Recovery & Athletic Performance**: $15.0\ J/cm^2$ (Deep tissue 810nm / 850nm)
  - **Deep Joint & Chronic Pain Relief**: $22.0\ J/cm^2$ (Near-Infrared penetration)
  - **Hair Growth & Scalp Stimulation**: $6.0\ J/cm^2$
- 📏 **Distance & Irradiance Quick-Select**: Fast benchmarks for 6", 12", 18", and 24" treatment distances.
- 📊 **Arndt-Schulz Biphasic Curve Checker**: Warns users if their dose is insufficient or risks cellular inhibition from over-dosing.
- ⏰ **Interactive Audio/Visual Session Timer**: Built-in countdown timer with automatic completion chime.
- 📱 **Mobile & Desktop Responsive**: Dark glassmorphic interface with zero external dependencies.

---

## 🔬 Photobiomodulation (PBM) Physics & Formulas

The total energy density (fluence) delivered to target biological tissue is governed by the optical formula:

$$\text{Energy Fluence } (J/cm^2) = \frac{\text{Power Density / Irradiance } (mW/cm^2) \times \text{Time } (\text{seconds})}{1000}$$

$$\text{Treatment Time } (\text{seconds}) = \frac{\text{Target Fluence } (J/cm^2) \times 1000}{\text{Power Density / Irradiance } (mW/cm^2)}$$

### Understanding the Arndt-Schulz Law (Biphasic Dose-Response)
In Photobiomodulation, biological response does not scale indefinitely with exposure time. Instead, it follows a biphasic curve:
1. **Sub-threshold (< 2 $J/cm^2$):** Insufficient photon density to trigger mitochondrial Cytochrome c Oxidase stimulation.
2. **Optimal Therapeutic Window (3 – 25 $J/cm^2$):** Maximum upregulation of ATP, reactive oxygen species signaling, and nitric oxide release.
3. **Inhibitory Window (> 50 $J/cm^2$):** Cellular exhaustion/saturation where benefits plateau or reverse.

---

## 🚀 Instant Deployment with GitHub Pages

You can host this calculator on your own GitHub Pages domain in 30 seconds:

1. Fork or push this repository to your GitHub account (`Synctherapy/Red-light-therapy-dosage-calculator`).
2. Go to **Settings** > **Pages** in your GitHub repository.
3. Under **Branch**, select `main` (or `master`) and folder `/ (root)`.
4. Click **Save**. Your calculator will be live at:
   `https://<username>.github.io/<repo-name>/`

---

## 📚 References & Research Resources

For in-depth device comparisons, third-party spectrometer measurements, solar meter verification guides, and Canadian buyer reviews:

- [Kala Red Light Therapy Reviews Canada](https://kalaredlighttherapyreviews.ca) - Independent device evaluations, irradiance benchmarks, and Canadian pricing guides.
- [Hamblin MR. Mechanisms and applications of the anti-inflammatory effects of photobiomodulation.](https://kalaredlighttherapyreviews.ca)
- [Biphasic Dose Response in Low-Level Light Therapy (Dose-Response Journal).](https://kalaredlighttherapyreviews.ca)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
