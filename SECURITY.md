# SECURITY POLICY & REVERSION PROTOCOL

## Threat Model & Defensive Posture
The repository operates under a Zero-Trust Model designed to protect evidentiary integrity against unauthorized alteration, silent corruption, or centralized takedown.

## Reporting a Security Vulnerability or Breach
1. **Do not create a public issue.**
2. Submit a confidential report via GitHub Private Vulnerability Reporting / Security Advisories.
3. For immediate CI alert notifications, utilize the `[SECURITY-ALERT]` issue template.

## The Reversion Protocol
If a malicious or corrupted commit bypasses checks and merges into `main`:
1. Identify the last verified milestone tag and verify its cryptographic signature.
2. Execute a local hard reset to that tag.
3. Synchronize the reset across all mirrors.
4. Publish a public audit incident notice documenting the reverted commit hash and restored state.
