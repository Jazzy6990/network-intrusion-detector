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
(to be added)