# Network Intrusion Detector

A machine learning system that classifies network traffic records as normal or malicious (DoS, Probe, R2L, U2R) and will present results through a Flask dashboard.

## Status
In progress. Baseline model done; model comparison and dashboard planned.

## Dataset
NSL-KDD (41 features per connection record: protocol, service, flags, bytes, duration, etc.). Download KDDTrain+.txt and KDDTest+.txt into `data/`.

## Approach
1. Explore and clean the data
2. Encode categorical features (protocol_type, service, flag)
3. Baseline Random Forest (binary: normal vs attack)
4. Compare with a second model; analyze precision, recall and feature importance
5. Flask app: upload a CSV, get flagged records and an attack-type chart
6. Store alerts in SQL
7. Stretch: read .pcap files with Scapy

## Tech
Python, pandas, scikit-learn, Flask, SQL

## Results
## Results (baseline Random Forest, KDDTest+)

| Class  | Precision | Recall | F1   |
|--------|-----------|--------|------|
| Normal | 0.65      | 0.97   | 0.78 |
| Attack | 0.97      | 0.61   | 0.75 |

Overall accuracy: 77%.

The model rarely raises false alarms (attack precision 0.97) but misses about
39% of attacks. KDDTest+ contains attack types absent from training, so
recall on unseen attacks is low, a known property of NSL-KDD.

Top features: src_bytes, dst_bytes, flag_SF, dst_host_same_srv_rate,
dst_host_srv_count.

Next: compare a second model and improve attack recall.