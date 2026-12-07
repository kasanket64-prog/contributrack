# ContribuTrack: An IoT-Assisted Collaborative Activity Review Prototype

**Technical manuscript draft — not peer reviewed or published**

Provisional attribution: ContribuTrack contributors. Final author identities, contributions, consent and order require verification.

## Abstract

Group activity records can be scattered across meetings, documents and informal recollections. The system organizes observations for review without claiming that they objectively measure effort. React and TypeScript provide a workspace with local browser demo mode or Supabase-backed storage and edge functions. A proposed sensor device and a simulator supply observations. Deterministic scoring and optional AI providers produce review indicators. Do not interpret voice, face or presence as an objective measure of individual effort. Hardware integration, fairness, privacy safeguards and unresolved dependency issues require further review.

## 1. Introduction and research objective

Group activity records can be scattered across meetings, documents and informal recollections. The system organizes observations for review without claiming that they objectively measure effort. The objective is to document the implemented software architecture and establish a reproducible evaluation protocol, not to assert independently demonstrated real-world effectiveness.

## 2. System design and implementation

React and TypeScript provide a workspace with local browser demo mode or Supabase-backed storage and edge functions. A proposed sensor device and a simulator supply observations. Deterministic scoring and optional AI providers produce review indicators.

## 3. Existing evidence

The repository describes a local demo and historical preliminary user testing involving five participants. The raw measurements and denominators are not available for independent verification. Physical device performance is not established.

### Historical study and hardware scope

The [preliminary study](../research/user-testing.md) describes five participants aged 18–24 performing session initiation, group activity and results review. Reported initiation success was 100%, voice detection 95%, and presence detection 98%. Detection denominators, ground truth, raw observations and exact revision are missing; these percentages cannot be interpreted as independently verified accuracy. Noise, lighting and network dependence were reported issues.

The [hardware concept](hardware-design.md) includes ESP32-CAM, microphone, ESP8266/ESP32, MPU6050, OLED and 18650 battery. The INR 3,000 estimate is not a verified bill of materials. Firmware, wiring, battery endurance and physical integration remain unverified.

### Reproduction and follow-up

Run npm ci, npm test, npm run typecheck, npm run lint and npm run build in an isolated checkout. Use synthetic demo records and test missing observations, session recovery and score consistency. For future consented sensor studies, independently annotate events, report denominators and confusion matrices by noise/lighting condition, and separate usability from detection accuracy. Do not use presence or voice as ground truth for effort. Dependency remediation remains an open release gate.

## 4. Evaluation methodology

Test workspace flows, simulator input, data provenance, scoring consistency and missing-input handling. A future consented study should evaluate usability and agreement with independently documented activity rather than treating biometric signals as ground truth.

For each experiment record the commit SHA, dependency versions, input provenance, environment, command, expected and observed outputs, failures and limitations. Freeze acceptance criteria before evaluation. Do not replace missing observations with estimated results.

## 5. Discussion and limitations

Do not interpret voice, face or presence as an objective measure of individual effort. Hardware integration, fairness, privacy safeguards and unresolved dependency issues require further review.

## 6. Conclusion

The project provides a prototype and a basis for further evaluation. Its software implementation, historical evidence and proposed experiments must remain distinct. This draft is not a claim of peer review, validated operational performance, or publication.

## 7. Repository sources and reproducibility

- [research/user-testing.md](https://github.com/kasanket64-prog/contributrack/blob/main/research/user-testing.md)
- [docs/hardware-design.md](https://github.com/kasanket64-prog/contributrack/blob/main/docs/hardware-design.md)
- [docs/user-journey.md](https://github.com/kasanket64-prog/contributrack/blob/main/docs/user-journey.md)

These are project sources, not an external literature review. Pin references to the archived revision and add verified scholarly sources before submitting a research manuscript. See the repository's release preparation checklist for author, rights, privacy and archive review. DOI and license remain pending.
