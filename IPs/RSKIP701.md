---
rskip: 701
title: SELFDESTRUCT Preserves Account Nonces
description: A destroyed account that outlived its creating transaction keeps its nonce
status: Draft
purpose: Sec
author: IS (@italo-sampaio)
layer: Core
complexity: 2
created: 2026-10-05
---
# SELFDESTRUCT Preserves Account Nonces

|RSKIP          | 701 |
| :------------ |:-------------|
|**Title**      |SELFDESTRUCT Preserves Account Nonces|
|**Created**    |05-OCT-26 |
|**Author**     |IS |
|**Purpose**    |Sec |
|**Layer**      |Core |
|**Complexity** |2 |
|**Status**     |Draft |

## Abstract

This RSKIP changes what happens to an account in the self-destruct set of a transaction when the account outlived the transaction that created it. At the end of the transaction, the account loses its code, its storage and its balance, but keeps its nonce. The RSKIP125 collision rule then refuses any later deployment at its address. A deleted account has nonce zero, the same as an account that never existed. When the account has nonce zero, deleting it leaves its nonce unchanged, so the account is deleted, as before activation.

## Motivation

Currently `SELFDESTRUCT` deletes the account in whose context it executes, at the end of the transaction. The account node and every node under it are removed from the Unitrie, so the nonce of the account is removed with its code, its storage and its balance. A later value transfer or call to the address creates a fresh account with nonce zero.

A contract deleted by `SELFDESTRUCT` can therefore be replaced in a later block by a contract with different code at the same address. RSKIP131 [1] refuses the redeployment only within the same block. The RSKIP125 [2] collision rule refuses a deployment at an address that has code or a non-zero nonce, and a deleted account has neither. This is the pattern of the Tornado Cash governance attack of May 2023, where a deployer deleted by `SELFDESTRUCT` was redeployed by `CREATE2` and recreated the proposal contract at its original address with different code [3].

This RSKIP keeps the nonce of an account in the self-destruct set that outlived the transaction that created it, so the RSKIP125 collision rule refuses any later deployment at its address. As in EIP-6780 [4], an account in the self-destruct set that was created in the same transaction is still deleted.

## Specification

### Definitions

A **call frame** is the execution context of the top-level call, of the top level of a contract creation transaction, or of one `CALL`, `CALLCODE`, `DELEGATECALL`, `STATICCALL`, `CREATE` or `CREATE2`.

The **executing account** of a call frame is the account at the address that `ADDRESS` returns in that call frame, the account whose balance and storage the call frame operates on. Under `DELEGATECALL` and `CALLCODE` that is the executing account of the calling call frame, not the account that holds the code.

An account is **created in the current transaction** when one of these holds:
- The current transaction is a contract creation for its address.
- A `CREATE` or `CREATE2` executed in the current transaction created a contract at its address, including when the init code executes `SELFDESTRUCT`.

This holds even when the address held a balance before the transaction.

A creation inside a call frame that reverts or ends in an exceptional halt is discarded with the call frame, as before activation, so the account is not created at all.

The **self-destruct set** of a transaction is the set of the executing accounts of the call frames that execute `SELFDESTRUCT` during it.

A call frame that reverts or ends in an exceptional halt, and a creation that fails after its init code returns, discard the accounts added to the self-destruct set within them, as before activation.

### The self-destruct set at the end of the transaction

At the end of the transaction each account in the self-destruct set is processed in one of two ways.

1. **Deleted.** An account created in the current transaction is deleted, as before activation. An account whose nonce is zero is also deleted, as before activation. The account node and every node under it are removed from the Unitrie. An account with nonce zero at the end of the transaction meets both of these conditions:
   - A contract creation transaction deployed it, at any height, or a `CREATE` deployed it before RSKIP125. Neither one raises the nonce of the new contract.
   - Its nonce has never been raised by `CREATE` or `CREATE2`.
2. **Cleared.** Any other account loses its code, its storage and its balance, and keeps its nonce. Every node under the account node is removed from the Unitrie. That covers the code node, the storage cells and the storage placeholder node, in the layout that RSKIP108 [5] describes. The account node remains with the same nonce, the same flags and a zero balance.

The nonce used in both cases is the nonce of the account at the end of the transaction. An account in the self-destruct set ends the transaction with a zero balance, including any balance it received after it was added to the self-destruct set.

The 24,000 gas refund for each account in the self-destruct set lowers the gas the transaction pays, as before activation, and the refund cap still applies. Every account in the self-destruct set, whether deleted or cleared, is recorded as deleted for the RSKIP131 check of the later transactions of the block. The RSKIP125 collision rule refuses a deployment at the address of a cleared account, because the nonce of that account is not zero.

The following table summarizes how an account in the self-destruct set is processed when it was not "created in the current transaction":

| Creation time | Creation mechanism | Account nonce at the end of the transaction | Before activation | After activation |
| :--- | :--- | :--- | :--- | :--- |
| After RSKIP125 | By contract creation transaction | 0 | Deleted | Deleted |
| After RSKIP125 | By contract creation transaction | Non-zero | Deleted | **Cleared** |
| After RSKIP125 | By `CREATE` or `CREATE2` | Never zero | Deleted | **Cleared** |
| Before RSKIP125 | By contract creation transaction or `CREATE` | 0 | Deleted | Deleted |
| Before RSKIP125 | By contract creation transaction or `CREATE` | Non-zero | Deleted | **Cleared** |

### Activation

This change requires a network upgrade. Before activation `SELFDESTRUCT` and the end-of-transaction processing of the self-destruct set keep the behaviour in force today, so that historical blocks replay to the same state.

## Rationale

**A non-zero nonce already refuses a new deployment.** Today `SELFDESTRUCT` deletes the account, and its nonce returns to zero. The RSKIP125 collision rule refuses a deployment at an address that has code or a non-zero nonce. A deleted account has neither, so its address accepts new code. When the account keeps its nonce, the same rule refuses that deployment. The account needs no new field or flag.

**Nonces never decrease.** Proposals that let an externally owned account run code rely on account nonces that never decrease. After activation, no consensus path lowers the nonce of an account that outlived its creating transaction.

**The contract is cleared, not kept.** EIP-6780 keeps the code and the storage of a destroyed contract, because deleting them alters an unbounded number of objects in the Ethereum state. In the Unitrie, the code and the storage of an account sit under the account node, so one subtree removal drops them. Clearing keeps the live state small. It also keeps what a destroyed contract does today: it has no code, so a call to it runs nothing.

**Some accounts are still deleted.** Deleting where it is safe keeps the live state small. An account created in the current transaction is deleted, as on Ethereum after EIP-6780. No other transaction ever saw its code.

Deleting a nonce-zero account is today's behaviour and removes no nonce. A contract deployed by a contract creation transaction starts with nonce `0`. A contract deployed by `CREATE` or `CREATE2` starts with nonce `1` from RSKIP125 on, at mainnet block 1,591,000. Before RSKIP125, `CREATE` also gave nonce `0`. Such a contract keeps nonce `0` until a `CREATE` or `CREATE2` it executes raises its nonce.

An account with nonce `0` at the end of the transaction therefore never created a contract. Its address comes from the nonce of its creator. That creator is an externally owned account, or a contract from before RSKIP125 that has already executed `CREATE`. After activation, the nonce of neither one decreases, so no later creation derives the same address. A creator deleted before activation cannot come back either, because `CREATE2` arrived with RSKIP125, so every creator of a contract from before RSKIP125 descends by `CREATE` or a contract creation transaction from an externally owned account, whose nonce never decreases. Keeping the account would add state and protect nothing.

## Backwards Compatibility

This change is a hard fork and therefore all full nodes must be updated. Blocks produced before activation are validated with the previous behaviour.

The following changes apply to a cleared account, that is, an account in the self-destruct set of a transaction after activation that was not created in that transaction and whose nonce at the end of that transaction is not zero.

- `EXTCODEHASH` of the address returns the keccak256 hash of empty data. Before activation it returns zero until a value transfer or a call recreates the account.
- A `CALL` to the address does not pay the 25,000 gas charged for a call to an account that does not exist.
- A `SELFDESTRUCT` that names the address as beneficiary does not pay the 25,000 gas charged for a beneficiary that does not exist.
- No contract can be deployed at the address again. Before activation a deployment was possible from the next block on. A balance sent to the address after destruction cannot be recovered by redeploying a contract there.
- Explorers and indexers should classify an address as a contract from its creation, not from its current code.

The `suicide` trace is still emitted for every `SELFDESTRUCT`, as on Ethereum after EIP-6780. It records the execution of the opcode and the balance transfer, not the removal of the account. A cleared account remains in the state after it. The trace is the same whether the account is deleted or cleared. The outcome is read from the state after the transaction.

Accounts deleted before activation are not affected.

## Test Cases

The cases use these names:

- `C` is a contract whose call data selects a sequence of one or more actions, executed in order: store `42` in storage slot `0`, `CREATE`, and `SELFDESTRUCT` with a beneficiary taken from the call data.
- `F` is a factory contract that deploys `C`.
- `B` is an account that exists before each case.

Before `C` executes `SELFDESTRUCT` in a case, it holds `42` in slot `0` and a non-zero balance.

A **deleted** `C` does not exist after the transaction, and `EXTCODEHASH` of its address returns zero. A **cleared** `C` keeps its nonce and has a zero balance, no code and no storage after the transaction. `EXTCODEHASH` of its address returns the keccak256 hash of empty data.

### Matrix

In each case an account calls `C` with beneficiary `B`, and `C` executes `SELFDESTRUCT`. The two State columns give the state of `C` after that transaction. The two Redeployment columns say whether a later deployment at the address of `C` can succeed.

| Case | `C` was created | `C` was created by | Nonce of `C` at the end of the transaction | State before activation | State after activation | Redeployment before activation | Redeployment after activation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | In the same transaction | `CREATE` or `CREATE2` | Any | Deleted | Deleted | Possible from the next block, as case 8 shows | Possible from the next block, as case 8 shows |
| 2 | After RSKIP125 | A contract creation transaction, and `C` has not executed `CREATE` or `CREATE2` | `0` | Deleted | Deleted | Never | Never |
| 3 | After RSKIP125 | A contract creation transaction, and `C` executed `CREATE` or `CREATE2` in an earlier transaction | `1` or more | Deleted | Cleared | Never | Never |
| 4 | After RSKIP125 | `CREATE2` by `F` with salt `s` | `1` or more | Deleted | Cleared | Possible. The same `CREATE2` by `F` in a later block succeeds. | Refused by the RSKIP125 collision rule. The same `CREATE2` by `F` in a later block pushes zero and consumes its gas. |
| 5 | After RSKIP125 | `CREATE` by `F` | `1` or more | Deleted | Cleared | Possible only if `F` is itself destroyed and redeployed by `CREATE2`, the Tornado Cash pattern | Refused by the RSKIP125 collision rule |
| 6 | Before RSKIP125 | A contract creation transaction or `CREATE`, and `C` has not executed `CREATE` or `CREATE2` | `0` | Deleted | Deleted | Never | Never |
| 7 | Before RSKIP125 | A contract creation transaction or `CREATE`, and `C` executed `CREATE` or `CREATE2` in an earlier transaction | `1` or more | Deleted | Cleared | Never | Never |

### Timing edges

8. A transaction makes `F` deploy `C` with `CREATE2` and salt `s`, then call `C` with beneficiary `B`. After the transaction `C` does not exist. The same `CREATE2` by `F` in a later transaction of the same block pushes zero under RSKIP131, and the same `CREATE2` in the next block succeeds.
9. A contract creation transaction deploys `C`, so `C` has nonce `0`. In a later transaction an account calls `C`, and `C` executes `CREATE` and then `SELFDESTRUCT` with beneficiary `B`. The `CREATE` raises the nonce of `C` to `1` before `SELFDESTRUCT` adds it to the self-destruct set. After the transaction `C` is cleared and has nonce `1`. Before activation `C` is deleted.
10. As case 4, but after `C` executes `SELFDESTRUCT`, another contract of the same transaction executes `SELFDESTRUCT` naming `C` as beneficiary, which moves a balance to `C` without running its code. After the transaction the balance of `C` is zero, and `B` has received only the balance `C` held when its own `SELFDESTRUCT` executed.
11. A contract creation transaction deploys `C`, and its init code stores `42` in slot `0` and executes `SELFDESTRUCT` with beneficiary `B`. After the transaction `C` is deleted, before and after activation.

### Beneficiary, re-execution and later calls

12. As case 4, but `C` names itself as the beneficiary. After the transaction `C` is cleared, and no account receives its balance. Before activation `C` is deleted, and no account receives its balance either.
13. As case 4, but after `C` executes `SELFDESTRUCT`, the transaction calls `C` again. The code of `C` runs again, and `C` executes `SELFDESTRUCT` a second time. The transaction receives the 24,000 gas refund for `C` once, because `C` is in the self-destruct set once. After the transaction `C` is cleared. Before activation `C` is deleted, and the refund is also received once.
14. After the transaction of case 4 that destroys `C`, and before `F` repeats the `CREATE2`, a contract calls `C`. The call runs no code. It is not charged the 25,000 gas for a call to an account that does not exist. Before activation it is charged.
15. After case 2, a contract calls `C` in a later transaction. The call runs no code, and it is charged the 25,000 gas for a call to an account that does not exist, before and after activation.
16. In a block before activation, `F` deploys `C` with `CREATE2` and salt `s`, and a later transaction destroys `C`, so `C` is deleted. After activation `C` still does not exist, and the same `CREATE2` by `F` succeeds.
17. Cases 1 to 15 replayed in blocks before activation produce the same state as before this RSKIP.

## Implementation

The change is confined to the end-of-transaction processing of the self-destruct set in `TransactionExecutor.finalization`. Before activation that processing calls `Repository.delete` on each account in the set. After activation, an account not created in the transaction and with a non-zero nonce is cleared instead, through a new `Repository.clearAccount` beside `delete`. It removes the code and storage subtrees under the account node and rewrites the node with the same nonce and flags and a zero balance. Telling the two cases apart needs the set of accounts created by the transaction. That set is kept in `ProgramResult` beside the self-destruct set, and it is merged or discarded with each call frame in the same way. Adding an account to the self-destruct set, the refund and the RSKIP131 record are unchanged. The implementation is in rskj PR #3772: https://github.com/rsksmart/rskj/pull/3772

## Security Considerations

This RSKIP closes the replacement of a contract in the self-destruct set by different code at the same address, for every contract that is cleared after activation. After activation no consensus path lowers the nonce of an account that outlived its creating transaction, so the RSKIP125 collision rule keeps refusing a deployment at the address of a cleared contract. An address that a user or a contract trusts can no longer receive new code through `SELFDESTRUCT` followed by a redeployment.

`SELFDESTRUCT` still removes code. A contract that calls a library that can execute `SELFDESTRUCT` still loses the library.

When an account in the self-destruct set names itself as the beneficiary, its balance is burnt, as before activation.

An account that runs third-party code through `DELEGATECALL` or `CALLCODE` can be cleared by that code, and after activation it can never be redeployed.

## References

[1] RSKIP131 Preventing CREATE2-after-SUICIDE in the same block https://github.com/rsksmart/RSKIPs/blob/master/IPs/RSKIP131.md

[2] RSKIP125 Create2 https://github.com/rsksmart/RSKIPs/blob/master/IPs/RSKIP125.md

[3] Explained: The Tornado Cash Hack (May 2023) https://www.halborn.com/blog/post/explained-the-tornado-cash-hack-may-2023

[4] EIP-6780 SELFDESTRUCT only in same transaction https://eips.ethereum.org/EIPS/eip-6780

[5] RSKIP108 More Efficient Unitrie Key Mapping https://github.com/rsksmart/RSKIPs/blob/master/IPs/RSKIP108.md

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
