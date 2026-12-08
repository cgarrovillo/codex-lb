## ADDED Requirements

### Requirement: Missing-tool-output validation envelopes engage continuity recovery

The service MUST classify `validation_error` with `param=input` or an absent parameter as a missing-tool-output continuity error when its message matches an existing supported missing-tool-output prefix.
It MUST NOT classify unrelated validation messages or errors with an explicit unrelated parameter as missing-tool-output errors.
The existing `invalid_request_error` classification MUST continue to require `param=input`.

#### Scenario: Validation error without a parameter

- **WHEN** upstream emits `validation_error` with an absent parameter and `No tool output found for function call call_abc.`
- **THEN** the existing missing-tool-output continuity handling engages

#### Scenario: Unrelated validation error

- **WHEN** upstream emits `validation_error` for an unrelated message or an explicit `tools` parameter
- **THEN** the missing-tool-output recovery does not engage

### Requirement: Rejected current HTTP bridge anchors cannot poison complete resends

When a missing-tool-output terminal error rejects a proxy-injected anchor that matches the bridge session's current completed response, the service MUST quarantine that bridge key through its existing bounded registry.
The next complete client resend MUST use the existing quarantine path without the rejected proxy-injected response anchor or stored-prefix trimming.
This rule MUST NOT quarantine explicit client anchors or a session whose current completed anchor has advanced beyond the rejected anchor.
Existing API-key settlement, account ownership, and session isolation MUST remain intact.
An older detached session's completion MUST NOT clear a missing-tool-output quarantine owned by the currently registered session.

#### Scenario: Complete resend recovers after missing tool output

- **GIVEN** a completed bridge response and a follow-up with a proxy-injected anchor
- **WHEN** upstream rejects that anchor with a supported missing-tool-output error
- **AND** the client resends its complete history
- **THEN** the resend reaches upstream without that rejected anchor
- **AND** its history remains complete
- **AND** another bridge key remains unaffected

#### Scenario: Explicit anchor remains explicit

- **WHEN** upstream rejects a client-supplied response anchor with a missing-tool-output error
- **THEN** this rule does not quarantine the bridge key
- **AND** a later explicit continuation retains the client's anchor

#### Scenario: Older rejected request cannot quarantine newer completion

- **GIVEN** a pending request with a proxy-injected anchor
- **AND** the bridge has since completed a newer response
- **WHEN** the older request receives a missing-tool-output terminal error
- **THEN** this rule does not quarantine the newer completed anchor
