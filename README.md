# Malkajgiri-municipal-tower-control
 ♻️ Malkajgiri Municipal Corporation — Smart Circular Recovery & HazMat Control Tower

A standalone municipal digital twin and dispatch control tower modeled on the **Medchal–Malkajgiri district** (~1,008 km² across 14 mandals). The platform integrates hybrid smart-bin IoT telemetry, supervised ML risk scoring, Explainable AI (XAI), multi-role fleet optimization, and an automated **Bhopal-style toxic release contingency protocol**.

## Key Capabilities
- **District Spatial Network (~1,008 km²):** Grounded on Medchal–Malkajgiri mandal clusters and major highway corridors (`NH-44`, `NH-65`, `NH-163`, and northern/eastern orbital bypasses) spanning five core zones (**Market**, **Industry**, **IT**, **Tech**, and **Hospital Area**) and two processing hubs (**Ghatkesar Bio-WtE Plant** & **Keesara E-Waste MRF / HazMat Facility**).
- **Hybrid Smart-Bin Telemetry & Predictions:** Estimates **Time-to-Overflow (hrs)**, **Methane & Smell Rising Risk (`ppm` / `%`)**, **Biowaste-to-Energy Yield (`kWh`)**, **E-Waste Recovery (`kg`)**, and **Sorting Contamination Penalties (`₹`)**.
- **Supervised ML Suite & XAI:** Benchmarks five classifiers (*Random Forest*, *Gradient Boosting*, *Logistic Regression XAI*, *Decision Tree*, and *SVM*) trained on 100,000 synthetic municipal records, with log-odds feature attribution explaining every dispatch priority.
- **Multi-Role Fleet Dispatch:** Routes **Bio-Waste-to-Energy Compactors**, **E-Waste & Tech Recycling Vans**, **Bio-Hazard & Odor Response Units**, and **Industrial Toxic & HazMat Containment Rigs** with flow-based ETA and top-3 corridor comparisons.
- **Bhopal-Style Emergency Contingency Mode:** Simulates an industrial chemical/toxic release with configurable wind-drift plume exclusion, automated corridor lockdowns for standard trucks, Hospital/Market zone shielding via orbital bypasses, and priority HazMat routing.
