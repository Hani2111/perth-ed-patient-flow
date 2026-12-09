# 02. Options Analysis and Recommendation

## Option A: Digital workflow optimisation

**Design principle:** fix the information and coordination gaps using existing digital infrastructure (EDIS, PAS, bed management, shared records, dashboards) without major restructuring or AI.

| Change introduced | Pain point addressed |
|-------------------|----------------------|
| Dispatch checks ambulance availability, live ramp status and ED capacity before selecting destination | P1, P2 |
| Digital pre-arrival notification and electronic handover form | P2, P4 |
| Automatic escalation alert to ED Flow Coordinator when no handover space | P2, P3 |
| Electronic triage entered directly into EDIS; auto-created encounter and auto-populated demographics | P6 |
| Automatic reassessment timer for patients in the monitored waiting area | Patient safety in waiting room (P5) |
| Real-time ED bed, waiting room and fast-track views for the Charge Nurse | P3, P5 |
| Live bed management dashboard; electronic admission requests and bed allocation | P9 |
| Electronic orders; automatic result notifications to clinicians | P7 |
| Access to patient summary record | P8 |
| Electronic discharge summary and e-prescribing | Documentation duplication |
| Immediate ward update of bed status to AVAILABLE | P10 |
| Electronic referrals to allied health and support services | Fragmented referrals |
| Real-time operational dashboards and reporting and analytics | Reactive coordination |

## Option B: Predictive AI-enabled coordination

**Design principle:** add a tenth lane, the *Enterprise AI Command & Care Coordination Centre*, that continuously collects live data from all hospital systems, predicts problems, and pushes guidance to operational teams.

| AI-supported capability | Intended effect |
|-------------------------|-----------------|
| AI demand-prediction dashboard and destination recommendation at dispatch | Avoid sending ambulances to predicted-congested EDs |
| Continuous ambulance telemetry; offload-delay risk prediction before arrival | Earlier preparation |
| AI-supported care-pathway recommendation; redirect to alternative pathway | Reduce unnecessary ED presentations |
| Forecasts of ED overcrowding, bed shortage, transfer congestion, staffing pressure | Proactive intervention |
| AI prioritisation of diagnostic urgency; urgent abnormal result identification | Faster critical results |
| AI-assisted documentation | Less clinician admin |
| AI prediction of discharge readiness; forecast of future bed availability | Proactive discharge planning |
| Recommended escalation actions; monitoring of intervention outcomes; continuous model updating | Closed-loop improvement |

## Comparison

| Criterion | Option A | Option B |
|-----------|----------|----------|
| Addresses root cause | Information flow and visibility | Information flow **plus** foresight |
| Implementation horizon | Short to medium term | Longer term |
| Builds on existing infrastructure | Yes | Requires deeper integration |
| Key prerequisites | System integration and process change | Interoperability, enterprise data integration, AI governance and oversight, cybersecurity, workforce training |
| Organisational change | Limited | Substantial (new coordination function) |
| Principal risk | Remains largely reactive | Delivery complexity; assurance burden; dependence on data quality |

*Assessment is qualitative. No cost or benefit quantification was available in the brief.*

## Recommendation

1. **Phase 1:** implement Option A as the operational platform.
2. **Enabler workstream (in parallel):** build interoperability, data quality, governance and workforce capability.
3. **Phase 2:** introduce Option B predictive capabilities incrementally, starting with the highest-value forecasts.

**Rationale:** Option A delivers achievable near-term improvement and creates the data foundation that Option B's predictions depend on.

## Open questions (for validation)

- Which existing systems already support the integrations assumed in Option A?
- What data quality and latency do the Option B predictions require?
- Which Option B use cases would trigger an AI assurance self-assessment?
