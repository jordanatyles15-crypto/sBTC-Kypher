# sBTC-Kypher

Clarity smart-contract project that manages a decentralized KYC verification registry. The contract (written in Clarity) lets users request verification, and lets the contract owner verify, reject, revoke verifications, and transfer contract ownership.

This repository is configured for Clarinet-based development and includes a minimal test harness under `tests/`.

## Quick links

- Contract source: `contracts/sBTC-Kypher.clar`
- Tests: `tests/sBTC-Kypher.test.ts`
- Clarinet configuration: `Clarinet.toml`

## Goals / What this contract does

- Allow any principal to request KYC verification by submitting KYC data (string up to 500 bytes).
- Track verification status per principal: 0 = not verified, 1 = pending, 2 = verified, 3 = rejected.
- Allow the contract owner to verify, reject, or revoke verification for addresses.
- Allow the contract owner to transfer contract ownership.

Note: The project name includes "sBTC-Kypher" — the contract implemented here is a decentralized KYC registry. If you expect token behavior or other features, please check the contract source and adjust naming accordingly.

## Prerequisites

- macOS / Linux / Windows
- Node.js (16+ recommended) and npm or yarn
- Clarinet (for building/testing Clarity contracts) — install from https://github.com/hirosystems/clarinet

Install Node deps:

```bash
npm install
# or
yarn install
```

If you don't have Clarinet installed, follow the README in the Clarinet repo. After installation you should be able to run `clarinet check` from the project root.

## Project layout

- `contracts/` — Clarity smart contract sources. The main contract is `sBTC-Kypher.clar`.
- `tests/` — Clarinet/Vitest test scaffolding (uses clarinet-js simnet helpers).
- `settings/` — environment settings (Devnet config, etc.).
- `Clarinet.toml` — Clarinet project configuration.
- `package.json`, `tsconfig.json`, `vitest.config.js` — Node/test configuration.

## Contract API (summary)

Below are the main public and read-only functions implemented in `sBTC-Kypher.clar`. For precise behavior, read the source.

Read-only

- `get-verification-status (address principal)` -> returns a record { status: uint, timestamp: uint, kyc-data: (string-utf8 500), verifier: principal }
  - If address is not present, defaults to status 0 and empty kyc-data.
- `is-contract-owner (address principal)` -> bool

Public

- `request-verification (kyc-data (string-utf8 500))`
  - Called by a user to submit KYC data. Sets status to `1` (pending) and records timestamp and submitted data.
  - Fails if kyc-data is empty or length > 500, or if caller already has a non-zero status.

- `verify-address (address principal)`
  - Only callable by the contract owner. Sets the target address status to `2` (verified).

- `reject-verification (address principal)`
  - Only callable by owner. Sets the target address status to `3` (rejected).

- `revoke-verification (address principal)`
  - Only callable by owner. Sets the target address status back to `0` (not verified).

- `transfer-ownership (new-owner principal)`
  - Only callable by owner. Transfers contract ownership to `new-owner` (with some validation to prevent unsafe values).

Error codes (from the contract)

- `ERR_UNAUTHORIZED` (u100) — caller not contract owner for owner-only operations
- `ERR_ALREADY_VERIFIED` (u101) — attempted to request verification when status is not `0`
- `ERR_NOT_VERIFIED` (u102)
- `ERR_INVALID_STATUS` (u103) — status change doesn't match allowed transitions
- `ERR_INVALID_INPUT` (u104) — invalid input (e.g., empty KYC data or invalid principal)
- `ERR_INVALID_NEW_OWNER` (u105)

## Usage examples

Using Clarinet (basic):

- Run contract checks (typechecks + unit tests defined in Clarinet):

```bash
clarinet check
```

- Run the Node test harness (if tests are configured in package.json):

```bash
npm test
# or
npm run test
```

Examples with Clarinet JS simnet (used in `tests/`):

These examples use the Clarinet JS testing helpers (the same pattern used in `tests/sBTC-Kypher.test.ts`). They show how to call read-only and public functions from a local simnet instance.

```ts
import { Tx, types } from '@hirosystems/clarinet';

// Read-only: get verification status
const statusResult = simnet.callReadOnlyFn(
  'sBTC-Kypher',
  'get-verification-status',
  [types.principal(someAddress)],
  callerAddress
);

// Public: request verification (user submitting KYC data)
const block = await simnet.mineBlock([
  Tx.contractCall(
    'sBTC-Kypher',
    'request-verification',
    [types.ascii('my-kyc-data-json-or-other-encoded-string')],
    callerAddress
  )
]);

// Public: owner verifies an address
const verifyBlock = await simnet.mineBlock([
  Tx.contractCall(
    'sBTC-Kypher',
    'verify-address',
    [types.principal(targetAddress)],
    ownerAddress
  )
]);

// Inspect receipts to see success/failure and events
console.log(block.receipts);
```

Adjust the exact helper names and imports based on the Clarinet / clarinet-js version you are using. The tests in this repo use a `simnet` helper available in the Clarinet test harness.

## Running tests locally

- Typecheck & run Clarinet checks:

```bash
clarinet check
```

- If a `test` script is present in `package.json`, run:

```bash
npm test
```

If you add more tests under `tests/`, they will be picked up by Clarinet or your preferred test runner (see `vitest.config.js`).

## Development notes & assumptions

- This README was created from the current contract implementation in `contracts/sBTC-Kypher.clar`. It is a KYC registry contract (not a token).
- The contract enforces several validation checks (max KYC string length, owner-only functions, and prevention of certain principal interactions). Review the Clarity code for edge cases and exact behavior.
- Assumption: the project targets Clarinet-based local development and uses clarinet-js for simnet-based tests; adjust commands if you use a different testing setup.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Open a PR with clear description and tests

Please keep pull requests small and focused. If you change contract behavior, add/modify tests under `tests/` to capture the new behavior.

## License

Add the appropriate license file (e.g., `LICENSE`) and update this section. If none present, the repository is currently unlicensed.

