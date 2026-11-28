# Changelog

## 0.1.0 (not tagged)

- Rust bridge that reads cryo-EM ingestion events from Kafka, attaches EMDB and
  EMPIAR reference context, compares the file header against it and republishes
  the event with a verdict.
- Container image and a k3s deployment: Kafka in KRaft mode, the bridge as a
  Deployment with probes.
