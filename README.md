# Disaster Recovery Training DApp

A decentralized application for registering participants and trainers, managing disaster-recovery training programs, and booking 30-minute training slots on the Ethereum blockchain. The project is built with **Truffle**, **Solidity**, and a lightweight **Web3** front end served by **lite-server**.

> **Note:** The `package.json` name (`pet-shop`) and `src/pets.json` are leftovers from the original Truffle Pet Shop template. The active application is the Disaster Recovery Training flow in `index.html` and `login.html`.

## Features

| Area | Description |
|------|-------------|
| **Registration** | Participants, trainers, and admin applicants register on-chain with validated IDs and profile fields. |
| **Login** | Users sign in with their registered ID; the connected MetaMask account must match the ID’s wallet address. |
| **Owner dashboard** | Contract owner reviews and approves pending admin requests. |
| **Admin panel** | Approved admins update a participant’s training interest and mark training as completed. |
| **Slot booking** | Participants book 30-minute slots with trainers; booking fees are sent to a selected admin. |
| **Schedule** | View all trainer bookings in a simple table. |
| **Search** | Look up participants registered in a given district. |

### Training topics

- First Aid  
- Shelter Rebuild  
- Food Safety  

### ID rules

| Role | ID prefix | Example |
|------|-----------|---------|
| Participant | `P` | `P001` |
| Trainer | `T` | `T001` |
| Admin / Admin request | `A` | `A001` |

IDs must be at least 4 characters and unique on-chain.

## Tech stack

- **Smart contract:** Solidity `0.8.16` — `contracts/DisasterRecoveryTraining.sol`
- **Blockchain tooling:** [Truffle](https://trufflesuite.com/)
- **Front end:** HTML, jQuery, Web3.js, Truffle Contract (CDN)
- **Local dev server:** [lite-server](https://github.com/johnpapa/lite-server) with BrowserSync
- **Wallet:** [MetaMask](https://metamask.io/) (recommended) or a local JSON-RPC node at `http://127.0.0.1:8545`

## Project structure

```
446v2/
├── contracts/
│   └── DisasterRecoveryTraining.sol   # Main smart contract
├── migrations/
│   └── 1_deploy_contracts.js          # Deploys contract with 0.01 ETH booking fee
├── build/
│   └── contracts/                     # Compiled artifacts (after `truffle compile`)
├── src/
│   ├── index.html                     # Registration page
│   ├── login.html                     # Login, booking, admin & search UI
│   ├── js/
│   │   ├── app.js                     # Registration logic
│   │   └── login.js                   # Login & dashboard logic
│   └── pets.json                      # Unused (Pet Shop template remnant)
├── test/                              # Placeholder for Truffle tests
├── bs-config.json                     # lite-server: serves `src` + `build/contracts`
├── truffle-config.js                  # Networks & Solidity compiler settings
└── package.json
```

## Prerequisites

Install the following before running the project:

1. **Node.js** (LTS recommended) — [nodejs.org](https://nodejs.org/)
2. **Truffle** — `npm install -g truffle` or use `npx truffle` for each command
3. **Ganache** (or another local Ethereum node) on `127.0.0.1:8545` — [Ganache](https://trufflesuite.com/ganache/)
4. **MetaMask** browser extension, configured for your local chain (chain ID often `1337` for Ganache)

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Start a local blockchain

Launch Ganache (or equivalent) and ensure it listens on **host** `127.0.0.1` and **port** `8545`, matching `truffle-config.js`.

Import at least one Ganache account into MetaMask for signing transactions.

### 3. Compile and deploy the contract

```bash
truffle compile
truffle migrate --reset --network development
```

This deploys `DisasterRecoveryTraining` with an initial **booking fee** of `0.01` ETH (see `migrations/1_deploy_contracts.js`). The deployer account becomes **owner** and the first **admin**.

After migration, `build/contracts/DisasterRecoveryTraining.json` is available. **lite-server** serves both `src/` and `build/contracts/` (see `bs-config.json`), so the front end can load the artifact without copying files manually.

### 4. Run the front end

```bash
npm run dev
```

Open the URL shown in the terminal (typically `http://localhost:3000`).

- **Register:** [http://localhost:3000/index.html](http://localhost:3000/index.html)  
- **Login:** [http://localhost:3000/login.html](http://localhost:3000/login.html)

### 5. Connect MetaMask

1. Connect MetaMask to the same network as Ganache.  
2. Select the account you used (or will use) for registration.  
3. Approve the connection when the dApp requests `eth_requestAccounts`.

If the contract is not deployed on the current network, the UI will show a warning. Re-run `truffle migrate --reset --network development` against the chain MetaMask is using.

## Usage overview

### Registration (`index.html`)

1. Connect your wallet.  
2. Choose role: **Participant**, **Trainer**, or **Admin Request**.  
3. Fill in ID, name, age, gender, district, and (for participants) training interest.  
4. Submit and confirm the transaction in MetaMask.

Admin requests stay pending until the **contract owner** approves them on the login page.

### Login (`login.html`)

1. Enter your registered **User ID** (must match the connected wallet).  
2. View your profile.  
3. **Participants:** book available trainer slots (pay the on-chain booking fee to the selected admin).  
4. **Admins:** update participant records from the admin panel.  
5. Anyone logged in can load the **training schedule** or **search by district**.

### Owner

When the connected account is the contract `owner`, the login page shows pending admin requests and **Approve** buttons instead of the normal login form.

## Smart contract highlights

- **Roles:** Participant, Trainer, AdminRequest, Admin (plus contract owner).  
- **Slots:** 30 minutes (`SLOT_DURATION`); slot start times must align to 30-minute boundaries.  
- **Booking fee:** Configurable by owner via `setBookingFee`; default set at deploy time.  
- **Views:** Trainers, participants, admins, bookings, district counts, and lookup by ID.

See `contracts/DisasterRecoveryTraining.sol` for the full API and events.

## Configuration

| File | Purpose |
|------|---------|
| `truffle-config.js` | Development network `127.0.0.1:8545`, Solidity `0.8.16` |
| `bs-config.json` | Serves `./src` and `./build/contracts` |
| `migrations/1_deploy_contracts.js` | Constructor arg: booking fee in wei (`0.01` ether) |

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start lite-server with live reload |
| `npm test` | Not configured (placeholder in `package.json`) |

Truffle commands (run manually):

```bash
truffle compile
truffle migrate --network development
truffle console --network development
```

## Troubleshooting

| Issue | What to try |
|-------|-------------|
| “Contract not deployed on this network” | Run `truffle migrate --reset --network development` with Ganache running; ensure MetaMask uses the same chain ID. |
| “ID does not match connected MetaMask account” | Log in with the same wallet address used at registration. |
| Transaction reverts on register | Check ID prefix (`P` / `T` / `A`), length ≥ 4, and that the address is not already registered. |
| Booking fails | Confirm correct booking fee, slot alignment, slot not already booked, and recipient is an approved admin. |
| No MetaMask | The app falls back to `http://127.0.0.1:8545`; signing still requires an unlocked local account. |

## License

This repository includes the [MIT License](LICENSE) from the Truffle Pet Shop template. Project-specific PDFs (`DApp Summer25 Final.pdf`, `Ethereum Project_ Summer25.pdf`) may contain additional course or submission requirements.

## Related documentation

- [Truffle documentation](https://trufflesuite.com/docs/truffle/)  
- [Web3.js](https://web3js.readthedocs.io/)  
- [MetaMask developer docs](https://docs.metamask.io/)
