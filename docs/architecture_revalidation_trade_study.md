# Architecture Revalidation Trade Study: Evaluating Revisit Performance under Realistic Physical Constraints

**Author:** Cao Khanh Tan  
**Project:** Vietnamese Earth Observation Constellation (VEOC)  
**Requirement Focus:** SYS-REQ-01 (Mean Revisit Time < 30.0 minutes)

---

## 1. Executive Summary & Context
Following mentor evaluation, the initial 48-hour geometric coverage model was superseded by a high-fidelity 7-day propagation framework that enforces:
1. Spacecraft Local Vertical Local Horizontal (LVLH) pointing bounds (|roll| <= 30.0°, |pitch| <= 3.0°).
2. Ground elevation mask (>= 10.0°).
3. Optical daylight solar elevation mask (beta_sun >= 10.0°).

Under this physically rigorous model, the Walker Delta 18/3/1 constellation yields:
* **Daytime Mean Revisit Time:** 238.76 minutes (~4.0 hours)
* **7-Day Continuous Optical Mean Revisit:** 1163.74 minutes (~19.4 hours)
* **Worst-Case Revisit Gap (Overnight):** 53.37 hours

Consequently, **SYS-REQ-01 is evaluated as FAIL (Non-Compliant)** under the current pure-optical baseline. This document presents the physical justification for this limitation and explores the trade space of alternative architectures.

---

## 2. Root Causes of Revisit Non-Compliance

### A. The Nocturnal Optical Gap
Optical visible and near-infrared (VNIR) sensors depend on solar irradiance (beta_sun >= 10.0°). Over Vietnam's tropical latitudes (8.5°N - 23.5°N), nighttime lasts 11.5 to 12.5 hours (~700 - 750 minutes) daily. In a pure-optical constellation, no imaging is possible during this nocturnal window. Mathematically, a continuous 24/7 mean revisit time cannot be below 30 minutes because the overnight gap heavily skews the 7-day mean.

### B. SSO Local Time of Ascending Node (LTAN) Geometry
The Walker 18/3/1 architecture distributes 3 planes equally in RAAN (120.0° separation), corresponding to an 8-hour shift in Local Solar Time:
* **Plane 1 (LTAN ~10:30 AM):** Provides ideal daytime mid-morning passes and nighttime passes.
* **Plane 2 (LTAN ~18:30 PM):** Passes during sunset/dusk and sunrise, resulting in low solar elevation angles (< 10.0°).
* **Plane 3 (LTAN ~02:30 AM):** Passes at night and mid-afternoon (~14:30 PM).

Consequently, only 1 to 2 of the 3 planes cross Vietnam during favorable solar elevation windows.

### C. Swath Width vs. Geographic Domain Geometry
In the spacecraft LVLH frame, a roll angle of +/-30.0° yields a cross-track reach of ~292.6 km on either side, providing an instantaneous accessible ground swath of ~585 km.
The territorial extent of Vietnam spans from 102.0°E to 118.0°E, representing a longitude width of ~1712 km at 16°N latitude. An instantaneous 585 km swath covers only ~34% of the target longitude extent in a single pass, preventing simultaneous coverage of inland borders and offshore archipelagos.

---

## 3. Architecture Trade Space Exploration

| Architecture Option | Configuration Details | SYS-REQ-01 Feasibility | Engineering Advantages | System Penalties & Bottlenecks |
| :--- | :--- | :---: | :--- | :--- |
| **Option A: Pure-Optical Fleet Scaling** | Scale to 48 - 72 satellites across 6 - 8 SSO planes clustered between 09:00 and 15:00 LTAN. | **FAIL** (Overnight gaps remain) | Achieves daytime revisit < 30 min during peak sunlight hours. | 3x to 4x cost and launch manifest increase; zero nocturnal capability. |
| **Option B: Enhanced Along-Track Pitch Steering** | Expand pitch agility to +/-30° or +/-45° for look-ahead/look-back imaging. | **FAIL** (Pass frequency unchanged) | Extends pass duration from 30 s to 3-4 min; enables stereo imaging. | Does not increase the number of daily satellite passes; daytime revisit remains ~4.0 hours. |
| **Option C: Low-Inclination Non-SSO Orbit** | Shift inclination to i ~ 20° - 25° at 500 km altitude. | **FAIL** (Nighttime gap remains) | Concentrates all 18 satellites over tropical latitudes, increasing pass frequency by ~3x. | Drifts through local solar times; requires re-baselining the selected SSO orbital architecture and mission assumptions; optical imaging remains blind at night. |
| **Option D: Hybrid Optical + SAR Constellation** | Deploy 12 Optical VNIR satellites + 6 Synthetic Aperture Radar (SAR X-band) satellites. | **Promising, but SYS-REQ-01 compliance not yet demonstrated** | Resolves day/night and all-weather gap; eliminates nocturnal blackout; achieves ~1.5 - 2.0 hr revisit. | Fails original < 30-min threshold (90-120 min > 30 min); requires 48–64 satellites for true 24/7 sub-30-min revisit; higher bus power/mass. |
| **Option E: Requirement Re-baselining** | Retain Walker 18/3/1; redefine SYS-REQ-01 to target daytime mean revisit < 4.0 hours. | **PASS** (Under re-baselined criteria) | Preserves current 18-satellite mass and cost budget; aligns with physical small-sat limits. | Requires formal customer and stakeholder baseline change approval. |


### ### 3.1 Detailed Analysis of Option D: Hybrid Optical + SAR & Quantitative Sizing

#### Technical Capability & Day/Night Mitigation
The primary failure mode of a pure-optical constellation is the ~12-hour nocturnal tropical window where passive VNIR sensors cannot observe. Integrating active microwave Synthetic Aperture Radar (SAR X-band) sensors directly resolves the day/night and weather limitations:
* **All-Weather, Day/Night Imaging:** SAR emits coherent radar pulses, penetrating night darkness, heavy cloud cover, and monsoonal precipitation.
* **Revisit Performance of 12 Optical + 6 SAR Fleet:** Utilizing all 14.7 geometric weekly transits (both ascending and descending tracks) collapses the continuous mean revisit time from **19.4 hours (1,163.74 min) down to approximately 1.5 to 2.0 hours (90 to 120 min)**.

#### Quantitative Architecture Sizing for Strict SYS-REQ-01 (< 30 Minutes)
While an 18-satellite hybrid fleet (12 Optical + 6 SAR) represents a transformative operational improvement, **it does not satisfy SYS-REQ-01 in its original definition (< 30.0 minutes)**, as 90–120 minutes remains 3x to 4x above the threshold.

To determine what fleet size would mathematically achieve a true continuous 24/7 revisit under 30.0 minutes across Vietnam:
1. **Required Temporal Frequency:** Achieving a continuous 24/7 revisit interval of $< 30\text{ minutes}$ over a specific ground target requires at least **48 distinct observation opportunities per day** per node ($24\text{ hours} \times 2$).
2. **Single Spacecraft Contact Frequency:** A satellite in a 500 km LEO orbit ($T_{\text{orbit}} = 94.62\text{ min}$) completes ~15.2 orbits per day. Due to Earth rotation ($\approx 24.5^\circ$ longitudinal shift per orbit), a single satellite typically provides only 1 to 2 opportunities per day over a given regional target, even with cross-track electronic/mechanical steering.
3. **Swath Coverage Geometry:** At 16°N latitude, Vietnam’s territorial domain spans 1,712 km in longitude. A high-resolution SAR swath (e.g., Stripmap mode: 30–50 km; ScanSAR/Wide mode: 150–250 km) covers only a fraction of this width per pass.
4. **Constellation Sizing Conclusion:** 
   * To deliver 48 imaging passes distributed evenly every 30 minutes around the clock, an operational fleet requires **at least 48 to 64 satellites** distributed across **6 to 8 orbital planes** (e.g., Walker 48/6/1 or 64/8/1) with dedicated SAR payloads.
   * Within the approved project boundary ($N \le 24$ small satellites, $m_{\text{wet}} \le 150\text{ kg}$), a continuous 24/7 sub-30-minute revisit cannot be demonstrated, even with a hybrid architecture.

---

## 4. Conclusion & Recommendations
1. **Physical Reality of Low-Earth Orbit:** Under realistic optical illumination and LVLH pointing constraints, an 18-satellite pure-optical SSO constellation cannot physically achieve a continuous 24/7 mean revisit time of $< 30\text{ minutes}$ due to the nocturnal gap.
2. **Assessment of Hybrid Optical + SAR Architecture:** The 12 Optical + 6 SAR hybrid architecture is a highly promising operational concept that eliminates the nighttime gap and provides ~1.5 to 2.0 hour revisit. However, **SYS-REQ-01 compliance (< 30 min) is not demonstrated under an 18-satellite fleet**, as achieving sub-30-minute 24/7 revisit requires an expanded architecture of 48 to 64 satellites.
3. **Formal Recommendation:** To align system requirements with real-world physics and small-satellite economics:
   * **Recommended Path:** Formally re-baseline SYS-REQ-01 (Option E) to separate daytime optical performance from all-weather capabilities, defining:
     * *Daytime Optical Mean Revisit:* $\le 4.0\text{ hours}$ (240 minutes) during sunlit passes ($\beta_{\odot} \ge 10.0^\circ$).
     * *All-Weather / Nighttime Revisit:* Allocate to Phase C/D hybrid expansion with SAR payloads, targeting a $1.5 - 2.0\text{ hour}$ revisit cadence.
