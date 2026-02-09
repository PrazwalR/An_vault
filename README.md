# Anchor Vault Program

Solana Turbin3 Q4 2025

## Overview
A secure vault program built with Anchor framework for the Solana blockchain. This program allows users to initialize personal vaults, deposit SOL, withdraw SOL, and close vaults.

## Features
- **Initialize**: Create a new vault with PDAs (Program Derived Addresses)
- **Deposit**: Deposit SOL into your vault
- **Withdraw**: Withdraw SOL from your vault
- **Close**: Close the vault and reclaim all funds

## Test Results
All 14 tests passing ✅

```bash
  anchor_vault
    ✔ Initialize the vault (363ms)
    ✔ Deposit SOL into the vault (651ms)
    ✔ Withdraw SOL from the vault (484ms)
    ✔ Close the vault (495ms)

  anchor_vault - extended tests
    ✔ Initialize the vault (533ms)
    ✔ Fails to initialize the same vault twice
    ✔ Deposit of 0 lamports succeeds (no-op transfer) (462ms)
    ✔ Fails to withdraw more than vault balance
    ✔ Withdraw of 0 lamports succeeds (no-op transfer) (465ms)
    ✔ Fails when a different user tries to withdraw from the vault
    ✔ Fails when a different user tries to close the vault
    ✔ Fails to deposit after vault is closed
    ✔ Fails to withdraw after vault is closed
    ✔ Closing primary vault returns all funds (442ms)

  14 passing (5s)
```

## Deployment

**Network**: Devnet  
**Program ID**: `2nm3YS5xTUE8mr8gyuSo1xu79LpC4NCD99vKtnTY7MNe`

```bash
prazwal@MacBook-Pro-5 anchor_vault % anchor deploy --provider.cluster devnet
Deploying cluster: https://api.devnet.solana.com
Upgrade authority: /Users/prazw/.config/solana/id.json
Deploying program "anchor_vault"...
Program path: /Users/prazw/Desktop/anchor_vault/target/deploy/anchor_vault.so...
Program Id: 2nm3YS5xTUE8mr8gyuSo1xu79LpC4NCD99vKtnTY7MNe

Signature: 2TfNs4sHbVz5DspmuU4ZEjN8dT1E693k7rp3KRdxJPwK7Q7n6kfGRNaueAZWyTRStNRyeu9Mibe3Lzp7mURWUkYs

Deploy success
```

## How to Run

1. **Install dependencies**:
   ```bash
   yarn install
   ```

2. **Build the program**:
   ```bash
   anchor build
   ```

3. **Run tests**:
   ```bash
   anchor test
   ```

4. **Deploy to devnet**:
   ```bash
   anchor deploy --provider.cluster devnet
   ```

## Program Structure

- `programs/anchor_vault/src/lib.rs` - Main program logic with 4 instructions
- `tests/anchor_vault.ts` - Comprehensive test suite with 14 tests
- `Anchor.toml` - Anchor configuration

## Author
**Prazwal R** - Solana Turbin3 Program
