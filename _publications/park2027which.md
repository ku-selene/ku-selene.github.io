---
layout: pub_detail
title: "Which CI Logs Matter? Exploring Evidence for Recheck Prediction"
authors: "Ejun Park, Gabin An"
booktitle: "49th IEEE/ACM International Conference on Software Engineering (ICSE'27) - To appear 🇮🇪"
year: 2027
month: 2027-04
track: "NIER Track"
keywords: "Continuous Integration, Recheck Prediction, CI Logs, Evidence Selection"
---

# Abstract

Continuous Integration (CI) failures are not always caused by code changes; some arise from transient or environmental issues and may disappear upon rechecking. Unnecessary rechecks waste CI resources, while successful ones can prevent unnecessary patch reinspection, motivating recheck prediction. Existing approaches rely primarily on structured historical context, leaving historical CI logs largely unexplored. Using 1,545 human-requested rechecks from OpenDev, we investigate how prior CI logs can be used to predict recheck success. We examine three design choices: which log lines to retain, which historical jobs to include, and how to combine log-derived and structured features. Our preliminary results reveal three patterns. First, selecting failure-related lines using patterns derived from successful and non-successful logs outperforms longer log excerpts. Second, including both successful and non-successful jobs from preceding CI rounds improves prediction over using non-successful jobs alone, suggesting that failure-only histories omit useful information. Third, combining predictions from separately trained log-only and structured-context models outperforms direct feature concatenation, although gains over standalone models are modest. These findings motivate further investigation into how much log evidence is needed, what successful-job histories contribute, and when complementary predictors should be combined.
