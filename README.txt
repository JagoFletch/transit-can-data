CAN Intelligence dataset export
================================

Exported at (UTC): 2026-12-02T13:42:57Z
Database schema version: 5
Raw CAN frames: 2612127
Maximum frame ID: 2612127
Frame CSV chunks: 11
Networks: 2
Capture sessions: 11
Discovered messages: 46
Signal candidates across all analysis runs: 562
Latest signal-analysis status: completed

Contents
--------
frames-*.csv.gz
  Complete raw frame history, ordered by frame_id within each file.
  Data payloads are represented as uppercase hexadecimal strings.
  CAN IDs are represented as hexadecimal strings (for example, 0x123).
  Frame IDs are retained so the chunks can be reassembled in order.

networks.csv
captures.csv
messages.csv
message-dlc-stats.csv
signals.csv
observations.csv
interpretations.csv
signal-analysis-runs.csv
signal-analysis-message-state.csv
signal-candidates.csv

All CSV files include a header row. Empty tables still produce a header-only
CSV file. Timestamps and payloads are exported as stored in the database.

Privacy
------
This dataset contains vehicle-specific CAN telemetry and timestamps that may
reveal when the vehicle was used. Keep this export in a private repository.
Do not add the live SQLite database, credentials, Wi-Fi details, or unrelated
personal files.

The export is read-only: the source database and vehicle CAN network are not
modified. The script refuses to run while a capture or signal-analysis run is
active.
