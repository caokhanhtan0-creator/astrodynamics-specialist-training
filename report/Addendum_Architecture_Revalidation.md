# Formal Addendum: Capstone Architecture Revalidation & SYS-REQ-01 Status Update

**Document Ref:** FOC-CAPSTONE-ADDENDUM-01  
**Author:** Cao Khanh Tan  
**Supercedes:** Session 12 Capstone Technical Report (SYS-REQ-01 Verification Conclusion)

---

## 1. Purpose of Addendum
This formal engineering addendum documents the transition from the preliminary 48-hour geometric coverage model to the high-fidelity 7-day numerical simulation incorporating:
1. Spacecraft Local Vertical Local Horizontal (LVLH) body-frame pointing bounds ($|\text{roll}| \le 30.0^\circ$, $|\text{pitch}| \le 3.0^\circ$).
2. Minimum ground elevation mask ($\varepsilon \ge 10.0^\circ$).
3. Solar elevation daylight optical constraint ($\beta_{\odot} \ge 10.0^\circ$).

This addendum **officially supersedes** the preliminary conclusion in the Session 12 Capstone Report that Walker 18/3/1 satisfies SYS-REQ-01 with a 25.70-minute revisit time.

---

## 2. Revalidated Findings
Under realistic optical daylit conditions over a 7-day propagation horizon (20,161 time steps):
* **Operational Daytime Mean Revisit:** **238.76 minutes (~4.0 hours)**
* **7-Day Continuous Optical Mean Revisit:** **1163.74 minutes (~19.4 hours)**
* **Average Worst-Case Overnight Gap:** **53.37 hours**

### Revised System Requirements Compliance
* **SYS-REQ-01 (Mean Revisit < 30.0 min):** **FAIL (Non-Compliant)**. A 18-satellite pure-optical SSO constellation cannot physically achieve continuous sub-30-minute revisit due to the nocturnal optical gap (~12 hours of nighttime over Vietnam daily).
* **SYS-REQ-02 through SYS-REQ-06:** **PASS** (Orbit maintenance, 300 m/s propulsion capability, EOL disposal < 60 days, roll steering, and 150 kg mass remain fully verified).

---

## 3. Engineering Recommendations
1. **Hybrid Optical + SAR Sizing:** Transitioning to an active microwave SAR constellation resolves the day/night limitation. An initial 12 Optical + 6 SAR concept achieves ~1.5 - 2.0 hour revisit. Achieving continuous < 30-minute revisit 24/7 requires an expanded fleet of 48 to 64 satellites across 6 to 8 planes.
2. **Requirement Re-baselining:** Alternatively, re-baseline SYS-REQ-01 for optical small satellites to target a daytime mean revisit of $< 4.0\text{ hours}$ during sunlit windows.
