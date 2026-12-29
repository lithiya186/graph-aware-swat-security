Research Gap — AI-C01
Working research-gap statement
Existing research demonstrates the effectiveness of graph-based models for multivariate anomaly detection in industrial control systems. However, high aggregate detection scores do not necessarily establish reliable generalisation to unseen attacks or operational usefulness.
Prior work has shown that point-adjusted scoring can overstate performance (Kim et al., 2022), and recent benchmarks emphasise event-level evaluation. This motivates evaluating models using metrics that reflect both individual time-step predictions and the detection of complete attack events.
This project therefore investigates the performance of XGBoost, LSTM Autoencoder and Graph Deviation Network under controlled chronological and attack-held-out evaluation using SWaT process data. Particular attention will be given to event-level detection, false alarms, detection latency and the behaviour of models on potentially low-amplitude manipulation events.
Evidence and wording cautions
Kim et al. (2022), Towards a Rigorous Evaluation of Time-Series Anomaly Detection, show that point adjustment can substantially overstate time-series anomaly-detection performance.
The statement about recent benchmarks emphasising event-level evaluation should be supported with the relevant benchmark source when it is added to the references.
Do not claim that attack-held-out evaluation or alarm-budgeted evaluation has not previously been studied.
Do not state that every SWaT attack is low-amplitude or stealthy. Treat this as a behaviour to investigate where supported by the data.
Add claims about attack-held-out or alarm-budgeted evaluation only after reading and verifying the original sources.
Do not use point-adjusted F1 as the headline metric.
Evaluation implications
Report both point-wise and event-level results. Candidate point-wise metrics include precision, recall, F1, false-positive rate and PR-AUC. Event-level reporting should include attack-event recall, false alerts per hour and detection latency.
Define detection latency relative to the logged attack start time, and distinguish that from the time at which a physical process disturbance first becomes observable. Also distinguish detection latency from model inference latency.