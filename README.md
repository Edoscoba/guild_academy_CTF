# RationalVault Challenge Explanation
This challange contain a scenario where an attacker exploits a vulnerability in a fractional-share vault to drain funds.

The challenge involves:

- A **Setup** contract that initializes the system.

- A **RationalVault** contract that manages deposits/withdrawals using fractional shares.

- An **Exploit** contract that demonstrates the attack.


 ## Contract Structure

### RationalVault Contract

The RationalVault implements:

- Fractional shares using Rational numbers (numerator/denominator).

- Deposit/Withdraw functions (deposit, withdraw, mint, redeem).

- Share-to-Asset conversions with precision arithmetic.

### Setup Contract
The *Setup* contract initializes the challenge:

- Deploys a custom GREY ERC20 token.

- Deploys a RationalVault that accepts GREY deposits.

- Mints 6000 GREY, depositing 5000 into the vault.

- Allows users to claim 1000 GREY via claim().

- The challenge is solved when a user accumulates 6000 GREY.

### Exploit Contract
The Exploit contract executes the attack in 4 steps:

- Claims 1000 GREY (initial funds).

- Redeems 0 shares (triggering the vulnerability).

- Mints 1 share (taking over the vault).

- Redeems 1 share (draining the vault).

### The Vulnerability
#### Root Cause
The RationalVault has a critical flaw in its handling of zero-value share operations:

- When redeem(0) is called, the vault fails to properly update its state.

- This corrupts the totalShares calculation, allowing an attacker to mint 1 share = 100% ownership.

 ## Impact
- An attacker can bypass share accounting and drain the vault.

- The exploit requires only 3 transactions (claim, redeem(0), mint(1), redeem(1)).

### Technical Analysis
1. redeem(0) Corruption

- The vault calculates assets = shares / totalShares * totalAssets.

- If shares = 0, this should return 0, but due to precision errors in Rational math, it corrupts totalShares.

2. Minting 1 Share = 100% Ownership

- After redeem(0), totalShares is reset or invalidated.

- Minting 1 share makes the attacker the sole owner of the vault.

3. Draining the Vault

- Redeeming 1 share withdraws all 5000 GREY (since the attacker owns 100%).

### The Exploit (Step-by-Step)

#### Step 1: Claim 1000 GREY
```solidity
setup.claim(); // +1000 GREY
```
- The attacker gets initial funds.

#### Step 2: Redeem 0 Shares (Trigger Bug)
```solidity
setup.vault().redeem(0); // Corrupts totalShares
```
- This breaks the vault's accounting, making totalShares invalid.

#### Step 3: Mint 1 Share (Take Ownership)
```solidity
setup.vault().mint(1); // Now owns 100% of shares
```
- Since `totalShares` was corrupted, 1 share = 100% of the vault.

#### Step 4: Redeem 1 Share (Drain Vault)
```soldity
setup.vault().redeem(1); // Withdraws all 5000 GREY
```
- The attacker now has 6000 GREY (1000 from claim + 5000 from the vault).
