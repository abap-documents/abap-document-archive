# Changes

## Unreleased

- `archive.py`: an `export` that is refused (unknown version, wrong digest) no longer leaves an empty ZIP behind that blocks the next attempt. This is the fix from abap-output.

## 0.1.0

Archive lifecycle. Check state transitions before recording an event. An empty result rejects the action.
