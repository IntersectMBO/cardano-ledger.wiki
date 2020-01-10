# Shelley Roadmap

## Generators

| Generator | Status | Issue |
| ----- | ------ | ---- |
| **Delegation Certs** |
| RegKeyCert | DONE |
| DeRegKeyCert | DONE |
| RegPool | DONE |
| Delegation | DONE |
| GenesisDelegation | DONE |
| RegPool | DONE |
| RetirePool | DONE |
| InstantaneousRewards | DONE |
| "Certs with Script credentials" | **IN PROGRESS** | [#1123](../../issues/1123) |
| "Addresses with both Script/Key credentials" | **IN PROGRESS** | [#1125](../../issues/1125) |
| **Protocol Updates** |  |
| PParams | DONE |
| Update Proposals | **PARTIALLY DONE** | [#1111](../../issues/1111) (add explicit epochs) |
| **Tx** |  |
| Inputs | DONE |
| Single Output | DONE | |
| Multiple Outputs | **IN PROGRESS** | [#877](../../issues/877) |
| Tx Fees | **TODO** | [#876](../../issues/876) |
| Multi-sig | **IN PROGRESS** | [#873](../../issues/873) |
| Certificate | DONE | |
| Multiple Certificates | **TODO** | [#868](../../issues/868) |
| Withdrawals | **TODO** | [#874](../../issues/874) |
| Updates | **TODO** | [#1114](../../issues/1114) |
| **Block** | **IN PROGRESS** | [#1065](../../issues/1065) |
| OCert | **TODO** | [#1113](../../issues/1113) | 
| "Hashing with trivial unit" | **TODO** | [#721](../../issues/721) | 


## Trace Generators

| Trace Generator | Status | Issue |
| ----- | ------ | ----- |
| LEDGER STS | DONE |
| CHAIN STS | **IN PROGRESS** | [#1064](../../issues/1064) [#1065](../../issues/1065) |

## Properties

| STS | Property | Status | Issue |
| ---------- | ------ | ----- | ------ |
| DELEG | rewardZeroAfterReg | DONE |
| DELEG | credentialRemovedAfterDereg | DONE |
| DELEG | credentialMappingAfterDelegation | DONE |
| DELEG | rewardsSumInvariant | DONE |
| DELEG | instantaneousRewardsAdded | DONE |
| DELEG | instantaneousRewardsValue | DONE |
| DELEG | MIRentriesEndUpInMap | DONE |
| DELEG | MIRValuesEndUpInMap | DONE |
| DELEGS | rewardsDecreasesByWithdrawals | DONE |
| UTXO | feesNonDecreasing | DONE |
| UTXO | potsSumIncreaseWdrls | DONE |
| UTXOW | preserveBalance | DONE |
| UTXOW | preserveBalanceRestricted | DONE |
| UTXOW | preserveOutputsTx | DONE |
| UTXOW | eliminateTxInputs | DONE |
| UTXOW | newEntriesAndUniqueTxIns | DONE |
| UTXOW | noDoubleSpend | DONE |
| LEDGER | consumedEqualsProduced | DONE |
| LEDGER | feesNonDecreasing | DONE |
| LEDGER | potsSumIncreaseWdrls | DONE |
| LEDGER | preserveBalance | DONE |
| LEDGER | preserveBalanceRestricted | DONE |
| LEDGER | preserveOutputsTx | DONE |
| LEDGER | eliminateTxInputs | DONE |
| LEDGER | newEntriesAndUniqueTxIns | DONE |
| LEDGER | noDoubleSpend | DONE |
| POOL | registeredPoolIsAdded | DONE |
| POOL | rewardZeroAfterRegPool | DONE |
| POOL | poolRetireInEpoch | DONE |
| POOL | poolIsMarkedForRetirement | DONE |
| POOL | pStateIsInternallyConsistent | DONE |
| NEWEPOCH | rewardDecreaseEqualsTreasuryRewardPot | **TODO** wire up existing prop  | [#1134](../../issues/1134) |
| NEWEPOCH | circulationDepositsInvariant | **TODO** wire up existing prop | [#1135](../../issues/1135) |
| POOLREAP | removedAfterPoolreap | **TODO** wire up existing prop  | [#878](../../issues/878) |
| POOLREAP | nonNegativeDeposits | **TODO** wire up existing prop | [#1136](../../issues/1136) |
| POOLREAP | constantSumPots | **TODO** wire up existing prop | [#1137](../../issues/1137) |
| "Multi sig" | | **TODO** | [#499](../../issues/499) |
| "Overlay schedule" | | **TODO** | [#779](../../issues/779) |
| "Ocerts and KES" | | **TODO** | [#1122](../../issues/1122) |
| "Epoch transtitions" | | **TODO** | [#1116](../../issues/1116) |

