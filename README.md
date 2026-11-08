<!-- SPDX-License-Identifier: LGPL-3.0-only WITH LGPL-3.0-linking-exception -->

# cjry

Journey — the member-side lobby path.

## Scope

### Purpose

cjry is the member's resumable path through the lobby — active gate steps, handle, initial pins, passport presentation, community admission and credential renewal — with cvld as the only authority.

### Owns

- The lobby view: only active gates, exposed as headless step data any client can render, completable in any permitted order, resumable.
- The handle at registration.
- Requesting and renewing the community credential, sending the member back through the lobby on expiry, revocation, or a newer policy epoch, which disconnects Board.
- Presenting no-return and second-device warnings.

### Never

- Decide admission, credential lifetime, or probation itself.
- Show or enable inactive gates.
- Treat registration as admission.
- Submit raw private profile values to a gate, fabricate a provider, or collect evidence.

### States

Authenticated, Lobby (Missing / Ready), GateInProgress, Issuing, CredentialCurrent, NeedsLobby / Renewal on expiry or policy change, NoReturn on permanent expiry or key loss.

### Test obligations

- Real voucher and global proof flows; gates resume in any permitted order; replayed vouchers and wrong redeemers fail.
- Identical lobby warnings across API, CLI, and MCP.
- Expiry or revocation returns the member to the lobby and disconnects Board.
- Initial pins work; unconfigured pin-change and provider paths are refused.
- Full line and branch coverage with real round trips and no mocks of its own logic, including injected delay, duplication, loss, cancellation, clock regression, corruption, and storage conflicts.
- Per-community isolation with nothing exported across communities; bounded inputs and work; errors omit identifiers, plaintext, and secrets; uncertain outcomes reconcile without regenerating keys, proofs, or effects.

## Licence

LGPL-3.0-only WITH LGPL-3.0-linking-exception. See [LICENSE.md](LICENSE.md).
