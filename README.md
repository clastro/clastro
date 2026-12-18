# Sunghee Song

Data scientist, 6 years across healthcare and enterprise ML. I build models for settings
where a wrong answer is costly, and the checks that show whether they work. Currently based
in Seoul.

## What I work on

- **ECG and physiological time-series**: arrhythmia and pre-VF prediction, signal quality,
  waveform delineation. Model work that went through software medical device clearance.
- **LLM data agents**: an in-house agent that answers product questions from a `dbt` single
  source of truth (semantic models and metrics). I design its data foundation and the
  analysis rules it follows, and I keep its answers correct.
- **Verification**: leakage checks, cohort and causal design, and replaying the same question
  before and after a fix.

## Selected work

| Project | What it shows |
| --- | --- |
| [semantic-data-agent](https://github.com/clastro/semantic-data-agent) | A data agent built end to end on synthetic data: dbt + MetricFlow metrics, a prediction model served as a metric, analysis rules, a validated drill-down, objection checks before a cause is stated, and replay-based evaluation |
| [VF-Detection-Transformers-MIT-BIH](https://github.com/clastro/VF-Detection-Transformers-MIT-BIH) | Transformer over 20-second ECG windows, 30 to 180 minutes before VF onset (MIT-BIH SDDB / NSDB) |
| [Signal-Processing](https://github.com/clastro/Signal-Processing) | ECG preprocessing: bandpass and baseline filtering, transformations, energy features |

## Recognition

- **Grand Prize (1st place), Ministry of Health and Welfare Award**: HIRA Big Data Startup
  Competition 2024, team lead
- **Co-first author, Journal of the American Heart Association (2024)**: serial 12-lead ECG
  model for atrial fibrillation prediction, later approved by Korea's MFDS as a software
  medical device (2025)
- **Merged into [NeuroKit](https://github.com/neuropsychology/NeuroKit/pull/775)**: edge case
  fix in `ecg_delineate()`
- **Top 5% (5th place)**: DACON StarCraft II action data analysis, 2020

## Also

- LinkedIn: [linkedin.com/in/clastro](https://www.linkedin.com/in/clastro)
- ORCID: [0000-0001-6225-2412](https://orcid.org/0000-0001-6225-2412)
