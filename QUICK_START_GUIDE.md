# Quick Start Guide

## Overview
This guide provides the minimum steps required to get the assessment environment running. The application is a TypeScript/Node.js stack that interfaces with our staging services, evaluates end-to-end NFT campaign workflows, and exercises the same patterns used inside the blockchain protocol team.

## Prerequisites
- Node.js 20.x or later
- Yarn package manager (the project relies on Yarn workspaces and lockfiles)
- Modern Chromium-based browser (Chrome/Edge) for validation

### Install Yarn (if needed)
```bash
npm install -g yarn
yarn --version
```

## Installation
```bash
# From the project root
yarn install
```

## Available Scripts
```bash
# Start the assessment client with connected API services
yarn start

# Execute the automated test suite
yarn test

# Build a production bundle
yarn build
```

## Running the Application
```bash
yarn start
```

Access the client at `http://localhost:3624` and sign in with the provided assessment credentials (`mtngtest@chain.biz` / `testpassword`).

## Functional Scope
- Authentication with temporary assessment credentials
- NFT lifecycle management (draft, ready, live)
- Campaign creation, review, and publishing flows
- Rich media handling with validation rules
- Integration with the staging API services that mimic production data contracts
- Alignment with protocol-side NFT issuance flows, including metadata conformance and royalty enforcement hooks

## Blockchain Integration Context
- Staging endpoints emulate on-chain minting pipelines, including signature payloads and royalty routing metadata.
- Responses surface contract-facing payloads (collection addresses, token IDs) necessary for downstream deployment scripts.
- Error states map to protocol-level failures such as signature expiration, supply exhaustion, or policy rule violations.
- Keep the network console open to inspect `Authorization` headers, payload hashes, and nonce handling used by validators.
- Document any discrepancies between UI state and returned ledger data—these surface as integration risks when moving to mainnet/testnet environments.

## Troubleshooting
- **Command not found: yarn** – Install Yarn globally (`npm install -g yarn`) and restart the terminal.
- **Cannot find module / dependency errors** – Clear `node_modules` and rerun `yarn install`.
- **Port 3624 in use** – Stop the conflicting process or adjust the port in `package.json`.
- **Asset upload errors** – Ensure images are PNG or JPG within reasonable file-size limits.
- **Authentication failures** – Confirm the development server is running and re-fetch credentials if required.

## Assessment Expectations
- Follow the accompanying requirements to complete the workflow end-to-end.
- Keep console output clean; address warnings and errors proactively.
- Document any technical risks or assumptions you identify while testing.

Once the environment is verified, proceed to `TECHNICAL_ASSESSMENT_REQUIREMENTS.md` for the detailed task list.
