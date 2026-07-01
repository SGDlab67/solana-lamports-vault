# Solana Lamports Vault Challenge 🚀

This repository contains my solution to the **Solana Summer School** challenge: implementing a secure **Per-Transaction Withdrawal Limit** for a lamports vault using the Anchor framework.

Assignment: https://github.com/ASCorreia/solana-summer-vault

## 🎯 The Challenge
The goal was to modify an existing Solana vault program to allow users to set a maximum withdrawal limit when initializing their vault, and to enforce that limit on every subsequent withdrawal transaction to prevent mass draining of funds.

## 🛠️ What I Built & Learned

### 1. Modifying Program State (PDAs)
- Expanded the `VaultState` account to include a `max_withdraw: u64` field.
- Learned how Anchor's `#[derive(InitSpace)]` automatically calculates and allocates the exact byte space required for account data structures on-chain.

### 2. Instruction Parameters & Initialization
- Modified the `initialize` instruction signature to accept `max_withdraw` as an argument.
- Bound the user-provided limit into the PDA's state upon vault creation.

### 3. Enforcing Business Logic
- Implemented a boundary check inside the `withdraw` instruction.
- Used Anchor's `require!` macro to validate that the withdrawal `amount` is `<= ctx.accounts.vault_state.max_withdraw` before executing the Cross-Program Invocation (CPI) system transfer.

### 4. Custom Error Handling
- Created a descriptive custom error variant `ErrorCode::ExceedsMaxWithdrawal`.
- Learned how custom errors mapped through `require!` make transactions fail gracefully and return readable messages to frontend SDKs, rather than cryptic system errors.

### 5. Writing Robust Tests (LiteSVM)
- Updated the testing suite to serialize instruction data correctly with the new initialization parameter.
- Wrote boundary tests using Solana's `LiteSVM`:
  - **Happy Path:** Verified that withdrawing *exactly* at the limit succeeds.
  - **Failure Path:** Proved mathematically that withdrawing even 1 lamport over the limit fails with the correct error.

## 🏃‍♂️ How to Run

1. Make sure you have the [Solana CLI](https://docs.solanalabs.com/cli/install) and [Anchor](https://www.anchor-lang.com/docs/installation) installed.
2. Build the BPF program:
   ```bash
   cargo build-sbf
   ```
3. Run the test suite:
   ```bash
   cargo test
   ```

---
*Built during the Solana Summer School program.*
