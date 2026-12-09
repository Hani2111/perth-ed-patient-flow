# 01. Current-State (As-Is) Analysis

## Scope

The As-Is model covers five stages across nine swimlanes: Patient/Bystander, 000 Emergency Communication Centre, St John Ambulance, ED Triage Nurse, ED Charge Nurse / Patient Flow Coordinator, Emergency Physician / Registrar, Ward / Inpatient Services, Allied Health & Support Services, and Hospital Administration / Clinical Systems.

| Stage | Model page | What happens |
|-------|-----------|--------------|
| End-to-end overview, handover, admission, transfer, discharge | 1 | Patient journey from emergency recognition to disposition, with sub-processes and delay annotations |
| 000 call, triage questioning and dispatch | 2 | Priority (P1 to P3) assigned, nearest ambulance identified, destination hospital chosen, ED notified |
| ED triage and streaming | 3 | Nurse triage, data entry to EDIS, streaming, cubicle allocation or waiting room |
| Clinical assessment, investigations, results | 4 | Doctor review, orders, result waiting, access to medical history |
| Discharge | 5 | Discharge letter, prescriptions, follow-up, bed turnaround |

## Pain-point register

| ID | Pain point | Evidence in the model | Impact |
|----|-----------|-----------------------|--------|
| P1 | Dispatch ignores hospital ramp status | Dispatch is based on GPS proximity and clinical suitability, not real-time ramp data | Ambulances sent to congested EDs |
| P2 | Ambulance ramping / offload delay | Annotated wait of "up to 4+ hours"; ambulances removed from service | Reduced fleet availability for new emergencies |
| P3 | No real-time bed visibility | Annotated as cause of offload and ED delays | Beds free but unknown to staff |
| P4 | Verbal and paper handover | "Verbal + paper handover; high risk of data loss"; clinicians doing admin work | Information loss; delay |
| P5 | Poor triage streaming | Annotated wait of 3 to 6 hours; no fast-track pathway; staff shortage | Long ED waits |
| P6 | Duplicate data entry | Triage data entered in EDIS and again at registration | Wasted effort; inconsistency |
| P7 | Disconnected diagnostic systems | Separate LIS/RIS; results not pushed; clinicians chase them (annotated 1 to 3+ hours) | Delayed decisions |
| P8 | Incomplete patient history | No full history across hospitals; phone calls to other hospitals or GP | Risk and delay |
| P9 | Manual bed requests | Phone to bed manager; whiteboard tracking (annotated 2 to 6 hours) | Boarding in ED |
| P10 | Manual bed turnaround update | Bed turnaround averaging 45 minutes; "often delayed, manual update required" | Slower patient flow |

## Stakeholder perspectives (from the case brief)

The executive report draws on four perspectives: a senior paramedic (ramp time and fleet availability), an emergency registrar (disconnected systems and chasing results), an ED charge nurse (whiteboards and manual coordination), and a patient advocate (clinical risk from prolonged ramping and delay). Refer to them by role in public material.

## Root-cause summary

The model attributes most delay to **information and coordination failure** rather than clinical capability: fragmented communication, disconnected systems, delayed decisions, and lack of predictive demand modelling.

## Caveat

Delay durations are annotations in the model and case brief. They have not been verified against published WA performance data.
