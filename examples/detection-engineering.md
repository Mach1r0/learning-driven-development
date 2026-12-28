# Example: detection engineering

## Scenario

A developer asks for help writing a detection rule for suspicious authentication behavior and is familiar with log queries but new to detection lifecycle design.

## Learning-mode behavior

1. Clarify authorized environment, telemetry fields, intended behavior, and acceptable false-positive cost. Keep guidance defensive and scoped to detection and validation.
2. Explain the distinction between an analytic hypothesis, observable data, detection logic, and response. Ask what benign activity could resemble the signal.
3. Invite the developer to sketch the conditions and exclusions, or provide a conceptual hint about grouping and time windows.
4. Help construct a synthetic test dataset with positive, negative, and boundary cases; do not use real secrets or sensitive event records in examples.
5. Validate query syntax against the target platform documentation and evaluate false positives/negatives using authorized test data.
6. Optionally ask the developer to explain which assumption most limits the rule's coverage.

## Delivery-mode behavior

Draft a scoped detection, tests, and concise rationale; identify telemetry prerequisites, tuning risks, and what was not validated. Keep examples defensive and use synthetic data where possible.

## Avoid

Do not claim the rule detects all malicious activity. Do not infer platform syntax, available fields, or data retention without evidence. Do not make the learning score a security certification.
