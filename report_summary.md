# OpenStack System Log Analysis — Quantitative Results Summary

- **Dataset Mode**: `FULL`
- **Total Parsed Log Records**: `207,636` lines
- **Sampling Period**: `2017-05-14 19:39:01.445000` to `2017-05-17 12:02:35.320000` (Span: `2 days, 16:23:33.875000`)
- **Unique Components**: `12` | **Unique Templates**: `406`
- **Log Level Breakdown**: `{'INFO': 204506, 'WARNING': 3118, 'ERROR': 10, 'CRITICAL': 2}`
- **Burst Threshold (95th Percentile)**: `151.00` (events / min), detected `98` burst intervals.
- **Instance-Level Anomaly Detection (Heuristic vs. Ground Truth)**:
  - Evaluated VM Instances: `4135` (Known Anomaly Labels: `4`)
  - Confusion Counts: `TP=0`, `FP=407`, `TN=3724`, `FN=4`
  - Metrics: `Precision = 0.0000`, `Recall = 0.0000`, `F1 = 0.0000`
