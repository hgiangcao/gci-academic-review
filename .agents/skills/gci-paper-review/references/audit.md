# Manuscript audit

1. Reconstruct the central result in your own words before judging it. Identify what changes relative to the nearest work and what the author actually attributes to that change. Check whether negative results or practical insights carry value independently of leaderboard rank.
2. Trace every main result back to the data or proof. Cross-check abstract, methods, equations, plots, captions and discussion. For datasets check provenance, labels, missing classes and overlap across subjects, sites, episodes or time. Inspect whether preprocessing or model selection used held-out information. Distinguish risk from demonstrated leakage.
3. Check baseline versions, tuning effort, training budget, sensor inputs and identical test conditions. Separate system gains from component effects. Request a matched comparison only when a specific attribution depends on it. If impossible, suggest the narrowest defensible wording.
4. For theory, derive the key implication under the stated assumptions and try a boundary case. For empirical work compare variability with effect magnitude, inspect failure cases and subgroup coverage. For systems trace end-to-end latency, hardware, throughput and reliability when relevant. Never require hardware evidence for a simulation-only claim.
5. Test reproducibility by reconstructing the procedure from available settings, splits, stopping rules, versions and evaluation scripts. State which particular omission prevents a check. Distinguish missing documentation from actual failure to replicate.
6. For revisions map each previous issue to the response, changed passage and new evidence. Mark resolved, partial, open or regressed. Check if fixes introduce new inconsistencies.

Calibration example: A 70% to 77% increase is 7 percentage points or 10% relative. If only the label is wrong, treat it as minor. Escalate if the claimed threshold depends on that calculation.
