# Experimental protocol v0.1

Personal N-of-1 exploratory study, not clinically validated. Historical informal sessions are pilot observations only, not a formal baseline. No historical measured baseline exists. No diagnostic or normative interpretation.

## Hypotheses
H1 rapid early adaptation with repeated practice; H2 naturally occurring exercise associated with improved retrieval; H3 fatigue/time awake associated with reduced performance; H4 lyrical music interferes more than silence/instrumental; H5 transfer to unseen words; H6 spelling improves with practice; H7 latency improves independently of accuracy; H8 context improves accuracy and latency relative to definitions.

## Conditions
Record UTC time, local offset, sleep hours, time awake, recent exercise type/duration/time, mental workload, caffeine and alcohol (optional, naturally occurring only), music none/instrumental/lyrical, subjective fatigue and concentration 1–10, device/input type. Missing values explicitly unknown. Never ask participants to deliberately consume alcohol or deprive themselves of sleep. Keep conditions private.

## Measurements
T0 prompt visible (render boundary proxy); T1 first input; T2 last answer-changing input; T3 submission or skip. Monotonic browser clock, actual precision recorded; T1-T0 includes reading and motor initiation, not pure retrieval. T2-T1 typing/editing, T3-T2 verification, T3-T0 total. Record input events within answer field only, composition/paste, focus/visibility interruptions, corrections, actual exposure count, prompt variant, dataset/protocol version, difficulty, seed, mode and cues. Never record global keystrokes. Skips are censored outcomes, not zero latency. Preserve interrupted trials and flag for analysis. No visible clock.

## Analysis plan
Report per-condition counts, exact/semantic accuracy, spelling errors, skip rate, median and p90 latency among correct uninterrupted trials, fraction >30s, latency distributions and accuracy-latency tradeoff. Separate device and exposure strata. Retention: immediate after interference and at actual 24h/3d/7d delays. Adaptation: compare first five evaluation blocks to next five, then estimate slope and plateau; provisional prediction >=20% reduction in median latency without accuracy loss, or >=15 percentage-point accuracy improvement without latency increase. These are engineering thresholds, not clinical cutoffs; revise prospectively before baseline, not after looking at results. H5 requires unseen difficulty-matched evaluation words; reserve holdout until periodic checkpoints. H8 counterbalance prompt formats with matched difficulty, same clues, random order and exposure tracking; avoid same word in both conditions within one block. For H4 use randomized audio blocks where practical; do not infer causation from uncontrolled sessions. Report uncertainty and sample size, missingness and exclusions. Avoid comparing adaptive practice scores as if difficulty were constant.

## Baseline
First collect fixed-tier, consistent-device evaluation blocks on several ordinary rested days before claiming improvement. No deliberate intoxication or sleep restriction. A useful initial target is ten blocks per format over multiple days, then review variance before deciding sample size. Preserve protocol versions. Results may motivate discussion with a clinician but cannot establish or exclude cognitive decline.
