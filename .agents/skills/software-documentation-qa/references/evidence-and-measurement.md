# Evidence and measurement

## Functional evidence
- Derive evidence needs from the requested scope and SRS. Capture actual application screens for relevant platforms (for example web and Android) and actual outputs of distinctive features (for example interactive 3D previews) when applicable.
- Link each evidence item to a requirement or feature, scenario, and observed result. Use readable screenshots with relevant states and context; avoid redundant screenshots.
- Never fabricate screenshots, substitute mockups for runtime evidence without labeling, or claim a feature works solely from source inspection. Redact secrets and personal data without altering substantive evidence.
- If execution or capture is blocked, state the missing environment, access, dependency, or data and the resulting verification limitation.

## Non-functional requirements
- Identify measurable acceptance criteria, units, workload, and thresholds from the SRS. Do not invent thresholds.
- When feasible, proactively run safe measurements using the available environment. Prefer existing project test tools. Do not run destructive tests, production load tests, or tests requiring unauthorized access.
- Record requirement ID, source revision, hardware/software environment, configuration, dataset/workload, measurement method, repetitions, units, observed values, acceptance threshold, result, and limitations as applicable.
- Use representative scenarios; distinguish latency, throughput, and resource consumption. Report appropriate statistics and sample size. Do not extrapolate local measurements into unsupported production guarantees.
- Classify results as Pass, Fail, Not verified, or Not applicable. If a threshold is missing, report observations without a compliance verdict. If blocked, record the reason and a reproducible proposed measurement method; never fabricate results.
