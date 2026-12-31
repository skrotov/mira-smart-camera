# Changelog

## v0.1.2 — 2026-12-31
- Web Audio countdown, capture and cancellation cues; unlock on camera button.
- Independent sound and voice toggles. iPhone audio testing pending.

## v0.1.1 — 2026-12-31
- Pin MediaPipe 0.10.21 and clarify loading errors.

## v0.1 — 2026-12-31
- Initial mobile camera prototype with manual capture, camera switching, MediaPipe face and gesture recognition, countdown and voice feedback.
- Session-only gallery with JPEG download. No persistent storage yet.
- Models loaded from external CDN; camera frames processed locally.
- Requires HTTPS and foreground camera permission. Physical iPhone testing pending.


## v0.2.0 — 2026-12-31
- Motion detection, EfficientDet object trap, interval and manual modes.
- Burst 1/3/5, JPEG/PNG, adjustable cooldown; lazy model loading.
- Device testing pending. Pre-capture and audio trigger not yet implemented.

## v0.2.1 — 2026-12-31
- Rear-facing camera default; enumerate available video inputs after permission and select by deviceId.
- Motion sensitivity 0–100%, zero disables detection; live threshold display.
- Guard camera startup against stale requests. Physical lens availability and device tests pending.
