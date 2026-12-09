# 04. Business Requirements Catalogue (Draft)

> **Provenance:** These requirements were **derived after the fact** from the Option A and Option B process models to show traceability from problem to solution. They are not stakeholder-validated and have no assigned priority. Wording follows "The system shall..." for clarity.

| ID | Requirement | Traces to pain point | Option |
|----|-------------|----------------------|--------|
| BR-01 | Dispatch shall display ambulance availability, live hospital ramp status and ED capacity when selecting a destination hospital. | P1, P2 | A |
| BR-02 | Paramedics shall transmit patient observations and handover information electronically to the destination ED before arrival. | P2, P4 | A |
| BR-03 | The system shall alert the ED Flow Coordinator automatically when handover space is unavailable. | P2, P3 | A |
| BR-04 | Triage data shall be entered once in EDIS and reused to create the encounter and populate demographics. | P6 | A |
| BR-05 | The system shall start an automatic reassessment timer for patients placed in a monitored waiting area. | P5 | A |
| BR-06 | Charge nurses shall see real-time ED bed, waiting room and fast-track availability. | P3, P5 | A |
| BR-07 | Admission requests and inpatient bed allocation shall be handled electronically through a live bed management dashboard. | P9 | A |
| BR-08 | Pathology and radiology orders shall be placed electronically and results pushed to the ordering clinician. | P7 | A |
| BR-09 | Clinicians shall be able to access a shared patient summary record. | P8 | A |
| BR-10 | Ward staff shall update bed status to AVAILABLE immediately on discharge, and the update shall be visible on dashboards. | P10 | A |
| BR-11 | Discharge summaries and prescriptions shall be completed electronically. | P4 | A |
| BR-12 | Allied health and support services shall receive referrals electronically and notify clinicians automatically when results or reports are ready. | P7 | A |
| BR-13 | The system shall forecast ED congestion, ambulance ramping, discharge delays, bed shortages and staffing pressure, and push alerts and recommendations to operational teams. | P2, P3, P9 | B |
| BR-14 | Dispatch shall receive an AI-supported destination recommendation based on predicted congestion. | P1 | B |
| BR-15 | The system shall predict discharge readiness and forecast future bed availability. | P9, P10 | B |
| BR-16 | The system shall record outcomes of recommended interventions and use them to update predictive models. | Closed-loop improvement | B |

## Non-functional considerations to confirm with stakeholders

Privacy and information sharing, cybersecurity, interoperability, auditability of AI recommendations, clinician override and human oversight, availability during peak demand, and accessibility.
