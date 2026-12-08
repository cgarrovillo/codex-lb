## Why

A native HTTP bridge conversation repeated seventeen missing-tool-output failures.
Upstream used `code=validation_error`. The existing classifier accepted only `invalid_request_error` with `param=input`.
Retries reused the rejected proxy-injected response anchor and trimmed complete client history.
Current upstream main and `v1.25.0-beta.9` retain the same classification gap.

## What Changes

- Recognize known missing-tool-output messages with `validation_error` and an absent or `input` parameter.
- Preserve strict classification for unrelated errors and explicit unrelated parameters.
- Quarantine the affected bridge key when upstream rejects its current proxy-injected anchor with a missing-tool-output error.
- Reuse the existing quarantine flow to send the next complete client resend without that anchor or prefix trimming.
- Preserve explicit client anchors, newer completed anchors, account ownership, and settlement paths.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `responses-api-compat`: missing-tool-output classification and HTTP bridge continuation recovery.

## Impact

The change affects the shared classifier and HTTP bridge terminal-event handling.
It reuses the existing bounded, session-scoped quarantine registry.
It adds no setting, dependency, migration, or version upgrade.
The deployment remains based on `1.24.0` and retains the earlier direct WebSocket backport.
