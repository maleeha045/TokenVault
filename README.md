# Vesting Vault

Linear ERC-20 vesting vault built on the `boiler-plate` Hardhat starter.

**Expected duration:** ~4-hour take-home  
**Stack:** Solidity `0.8.24`, Hardhat, OpenZeppelin Contracts

---

## Quick start

```bash
npm install
npx hardhat compile
npx hardhat test
```

---

## Behavior

| Action | Who | What happens |
|--------|-----|----------------|
| `createVesting(beneficiary, amount, start, duration)` | Owner | Pulls `amount` of the vault token via `transferFrom`, stores a new schedule |
| `release(scheduleId)` | Beneficiary | Transfers vested-but-unreleased tokens to the beneficiary |
| `revoke(scheduleId)` | Owner | Returns **unvested** tokens to the owner; vested remainder stays claimable via `release` |

### Linear vesting formula

```
if now < start:           vested = 0
if now >= start+duration: vested = totalAmount
else:                     vested = totalAmount * (now - start) / duration

releasable = vested - released
```

Time source: `block.timestamp`.

---

## Design decisions

| Topic | Choice |
|-------|--------|
| Token model | Real `IERC20` (OpenZeppelin `SafeERC20`). Admin must approve the vault before `createVesting`. |
| Schedules | Multiple schedules per beneficiary; each create gets a monotonic `scheduleId`. |
| Access control | OpenZeppelin `Ownable` for create/revoke; only the schedule beneficiary may `release`. |
| Safety | `ReentrancyGuard` on `release` / `revoke`; custom errors; CEI-style updates before external transfers. |
| Revoke | Caps `totalAmount` at the vested amount at revoke time so further time does not unlock more. |

### Events

- `VestingCreated(scheduleId, beneficiary, amount, start, duration)`
- `TokensReleased(scheduleId, beneficiary, amount)`
- `VestingRevoked(scheduleId, beneficiary, unvestedReturned, vestedRemaining)`

### View helpers

- `vestedAmount(scheduleId)`
- `releasable(scheduleId)`
- `getSchedule(scheduleId)`

---

## Tests covered

- Create happy path + multi-schedule
- Nothing releasable before start
- Exact half unlock at midpoint; full unlock after duration
- Partial then remaining release; no over-release / double-claim
- Auth failures (non-owner create/revoke, non-beneficiary release)
- Revoke returns unvested to owner and freezes further vesting

---

## Assumptions & known gaps

**Assumptions**
- Owner funds schedules from their own balance (approve + transferFrom).
- Start may be in the past (immediate partial vesting) or future.
- Integer division floors mid-period amounts (standard Solidity linear vesting).

**Out of scope / gaps**
- No cliff period.
- No pause / upgradeability.
- No batch create or beneficiary-index enumeration.
- Malicious / fee-on-transfer tokens are not supported; use a standard ERC-20.

---

## Acceptance checklist

- [x] `npx hardhat test` passes
- [x] Vesting formulas are explicit and readable
- [x] README lists commands, assumptions, and known gaps
