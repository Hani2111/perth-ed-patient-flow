# perth-ed-patient-flow
Business analysis of Perth ambulance ramping and ED congestion: current-state process model, two future-state options (digital workflow and AI-enabled coordination) and a phased recommendation. Academic case study.
# Reducing Ambulance Ramping and ED Congestion in Perth: A Business Analysis of One Current-State and Two Future-State Options

> **Project type:** Academic business analysis case study, Master of Business Analytics, Edith Cowan University (process modelling, options analysis, recommendation)
> **Domain:** Emergency health services, Perth, Western Australia
> **Status:** Complete (coursework). This is not a client engagement and is not affiliated with WA Health or St John WA.

## 1. Summary

This project analyses how patients move through Perth's emergency health system, from the 000 call to ambulance transport, ambulance handover, Emergency Department (ED) triage and treatment, inpatient admission, and discharge. It documents the current state (**As-Is**), designs two future-state options (**Option A** and **Option B**), compares them, and recommends a phased path.

- **As-Is:** a fragmented, reactive system in which departments rely on verbal and paper handover, whiteboards, and disconnected systems. This contributes to ambulance ramping, delayed bed allocation, duplicated data entry, and limited operational visibility.
- **Option A, digital workflow optimisation:** electronic ambulance pre-arrival notification and handover, live capacity-aware destination selection, integrated dashboards, automated escalation alerts, electronic orders, results, referrals and discharge summaries, and live bed management. It builds on existing infrastructure.
- **Option B, predictive AI-enabled coordination:** adds a new "Enterprise AI Command & Care Coordination Centre" lane that aggregates live operational data and forecasts congestion, ramping, discharge delays, bed shortages, deterioration risk and staffing pressure, then pushes recommendations to dispatch, triage, ED coordinators, physicians, wards and diagnostics.
- **Recommendation:** adopt Option A first as an achievable platform, while building the interoperability, governance and workforce capability needed to move to Option B.

## 2. Problem context

Ambulance ramping and ED overcrowding are often framed as demand problems. The As-Is analysis argues that a large share of the delay is caused by **coordination and information failures**: no real-time bed visibility, dispatch that does not account for hospital ramp status, manual bed requests, results that are not pushed to clinicians, and duplicated documentation.

## 3. Approach

1. Reviewed stakeholder perspectives supplied in the case brief (ambulance, ED nursing, emergency medicine, and patient advocacy roles).
2. Built a swimlane **As-Is process model** across nine actors, with annotated delay points and pain points.
3. Designed **Option A**, with each change annotated with the problem it addresses.
4. Designed **Option B**, adding a tenth lane for the AI coordination centre and AI-supported steps in existing lanes.
5. Compared the options on scope, time horizon, dependencies and risk, and wrote an executive recommendation informed by published Australian sources (see References).

## 4. Deliverables

| # | Artefact | File |
|---|----------|------|
| 1 | As-Is process model | `artefacts/ARTEFACT_1_As-Is_Model.pdf` |
| 2 | Option A to-be model (digital workflow) | `artefacts/ARTEFACT_2_Option_A_Model.pdf` |
| 3 | Option B to-be model (AI-enabled) | `artefacts/ARTEFACT_3_Option_B_Model.pdf` |
| 4 | Executive report (all three artefacts) | `artefacts/Executive_Report.pdf` |

Supporting analysis written for this repository:

| Document | Purpose |
|----------|---------|
| [`docs/01-current-state-analysis.md`](docs/01-current-state-analysis.md) | Pain points, evidence in the model, and impact |
| [`docs/02-options-and-recommendation.md`](docs/02-options-and-recommendation.md) | Option A vs Option B and the phased recommendation |
| [`docs/03-standards-alignment.md`](docs/03-standards-alignment.md) | How the work relates to Australian and WA standards and policy |
| [`docs/04-requirements-catalogue-draft.md`](docs/04-requirements-catalogue-draft.md) | Business requirements derived from the models |

## 5. Key findings (As-Is)

- **Ambulance ramping and offload delay.** Paramedics wait on the ramp for extended periods because handover space is unavailable and bed status is not visible; ambulances are out of service while they wait.
- **Dispatch is not capacity-aware.** Destination selection is based on clinical suitability and geography, not real-time ramp or ED capacity.
- **Manual bed management.** Admission bed requests are made by phone and tracked on a whiteboard; bed turnaround after discharge depends on manual status updates.
- **Fragmented information.** Triage, registration, laboratory and radiology systems are separate; results are not pushed and clinicians chase them; cross-hospital history may not be visible.
- **Duplicated data entry** between triage and patient registration.
- **Reactive coordination.** Overload is detected late through observation and verbal communication rather than through dashboards or alerts.

Delay figures shown in the models (for example, "4+ hours" on the ramp and "2 to 6 hours" for bed requests) are **annotations taken from the case brief and model, not independently measured data**.

## 6. Options at a glance

| Dimension | Option A: digital workflow optimisation | Option B: predictive AI coordination |
|-----------|-----------------------------------------|--------------------------------------|
| Core idea | Connect existing systems; make information electronic, shared and real-time | Add predictive intelligence and an enterprise coordination centre |
| Change scale | Incremental; no major restructure | Strategic transformation; new operational actor |
| Time horizon | Short to medium term | Longer term |
| Main dependencies | Integration of EDIS, PAS, bed management, shared records, dashboards | Enterprise data integration, interoperability, AI governance, cybersecurity, workforce training |
| Main benefit | Faster handover, less duplication, live visibility, earlier alerts | Earlier intervention, better bed utilisation, system-wide foresight |
| Main risk | Limited to reacting faster; does not forecast | Delivery complexity, governance and oversight burden |

## 7. Recommendation

A **phased strategy**: deliver Option A as the immediately attainable operational platform, and invest in the digital infrastructure, interoperability, governance and workforce capability that Option B will require.

## 8. Standards and policy context

The analysis was reviewed against Australian and WA frameworks relevant to a health setting, including the National Safety and Quality Health Service (NSQHS) Communicating for Safety Standard, the WA Government AI Policy and Assurance Framework, the WA Health AI Policy, and the Digital Service Standard as a design reference. This is a **desktop mapping, not a formal compliance assessment**. See [`docs/03-standards-alignment.md`](docs/03-standards-alignment.md).

## 9. Skills demonstrated

Current-state and future-state process modelling (swimlane notation) · stakeholder analysis · root-cause and pain-point analysis · options analysis and recommendation · requirements derivation and traceability · health-sector systems literacy (EDIS, PAS, bed management, ePCR, LIS/RIS) · executive communication · evidence-informed writing with Australian government sources.

## 10. Limitations and assumptions

- Academic case study based on a supplied brief; stakeholder perspectives are from the brief.
- No cost, benefit-realisation, or capacity-modelling data was available, so options are compared **qualitatively**.
- Delay figures are model annotations, not measured performance data.
- The models were not validated with operational staff.
- The standards mapping is indicative only.

## 11. Possible extensions

- Quantified benefits and cost-benefit analysis using published WA ED and ramping performance data.
- Stakeholder map and RACI; user stories with acceptance criteria.
- A benefits-realisation and KPI framework.
- AI Assurance Framework self-assessment for the Option B use cases.

## 12. Repository structure

```
perth-ed-patient-flow-ba/
├── README.md
├── artefacts/
│   ├── ARTEFACT_1_As-Is_Model.pdf
│   ├── ARTEFACT_2_Option_A_Model.pdf
│   ├── ARTEFACT_3_Option_B_Model.pdf
│   └── Executive_Report.pdf
└── docs/
    ├── 01-current-state-analysis.md
    ├── 02-options-and-recommendation.md
    ├── 03-standards-alignment.md
    └── 04-requirements-catalogue-draft.md
```

## 13. References

- ABC News. (2025, December 10). *WA health system turns to AI in bid to free up doctors, nurses.* https://www.abc.net.au/news/2025-12-10/wa-health-system-turns-to-ai-in-bid-to-free-up-doctors-nurses/106124964
- Agency for Clinical Innovation (NSW Government). (n.d.). *Automating indirect clinical tasks.* https://aci.health.nsw.gov.au/statewide-programs/critical-intelligence-unit/artificial/automating-indirect-clinical-tasks
- Australian Commission on Safety and Quality in Health Care. *Communicating for Safety Standard* (NSQHS Standards). https://www.safetyandquality.gov.au/standards/nsqhs-standards/communicating-safety-standard
- Government of Western Australia. *Artificial Intelligence Policy and Assurance Framework.* https://www.wa.gov.au/government/publications/wa-government-artificial-intelligence-policy-and-assurance-framework
- Digital Transformation Agency. *Digital Service Standard (v2.0).* https://www.digital.gov.au/policy/digital-service-standard

## 14. Use of tools
Microsoft Visio has been used to create and modify every changes in the each model.

AI writing tools (ChatGPT and Microsoft Copilot) were used to refine the wording of the original executive report. The analysis, models and recommendations are the author's own. *(Confirm this wording matches your institution's academic-integrity declaration.)*

## 15. Author and licence

**Author:** Summer (Hong Ha Nhi) Nguyen · [LinkedIn](https://www.linkedin.com/in/summer-nguyen92) · Perth, WA
**Licence:** [Choose, e.g. CC BY-NC 4.0 for documents, or "All rights reserved"]
