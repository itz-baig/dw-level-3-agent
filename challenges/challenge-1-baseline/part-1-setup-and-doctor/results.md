PS C:\Users\Hassan\Dev Weekends\dw-level-3-agent> python tools/doctor.py
[ok  ] Python: 3.14.0
[ok  ] SQLite FTS5 and bm25(): SQLite 3.50.4, bm25 score -0.000
[ok  ] Git: git version 2.56.1.windows.1
[ok  ] Disk space: 44.8 GB free here (models and runs need about 10 GB)
[ok  ] Ollama: reachable at http://localhost:11434
[ok  ] Models: both present
Timing 5 chat calls on qwen3:4b-instruct (the first one loads the model) ...
Seconds per call: 11.1, 2.3, 2.6, 2.4, 2.6
Median 2.6 s against the 8 s limit. Use the LOCAL path (model_path = "local").
Wrote doctor.json.
Required checks passed.

company: juniper
model path: local