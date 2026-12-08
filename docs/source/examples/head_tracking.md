# Head Tracking

This example enables daemon-side head tracking: Reachy Mini turns its head to follow the closest face, aiming at the nose. Detection runs inside the daemon (YuNet on ONNX Runtime), so the script only toggles tracking and polls the latest face target.

Run with:
```bash
python head_tracking.py
```

`start_head_tracking(weight=...)` accepts a blend factor: `1.0` lets tracking own the head, `0.0` pauses detection (freeing the head and CPU) without stopping the tracker — useful to hand the head back to an application between conversation turns.

The daemon reads three optional environment variables at startup to tune how the head follows the face (an invalid value logs a warning and keeps the default):

| Variable | Default | Meaning |
|---|---|---|
| `REACHY_MINI_TRACKING_P` | `0.15` | Fraction of the remaining angle error closed each 50 Hz control tick, in (0, 1]. It also sets how fast tracking hands the head back after a recentre; at `1` the hand-back is instant. |
| `REACHY_MINI_TRACKING_MAX_DPS` | `90` | Maximum head turn speed while tracking, in degrees per second, > 0. |
| `REACHY_MINI_TRACKING_LOST_S` | `2.0` | Seconds without a detected face before the head recenters, > 0. |

<literalinclude>
{"path": "../../../examples/head_tracking.py",
"language": "python",
"start-after": "START doc_example",
"end-before": "END doc_example"
}
</literalinclude>
