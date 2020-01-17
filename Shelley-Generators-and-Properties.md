# Generators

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
| "Certs with Script credentials" | DONE |  |
| "Addresses with both Script/Key credentials" | DONE |  |
| **Protocol Updates** |  |
| PParams | DONE |
| Update Proposals | **PARTIALLY DONE** | [#1111](../issues/1111) (add explicit epochs) |
| **Tx** |  |
| Inputs | DONE |
| Single Output | DONE | |
| Multiple Outputs | DONE |  |
| Tx Fees | **IN PROGRESS (s5)** | [#876](../issues/876) |
| Multi-sig | DONE |  |
| Certificate | DONE | |
| Multiple Certificates |  **IN PROGRESS (s5)** | [#868](../issues/868) |
| Withdrawals |  **IN PROGRESS (s5)** | [#874](../issues/874) |
| Updates | **IN PROGRESS (s5)** | [#1114](../issues/1114) |
| **Block** | DONE | [#1065](../issues/1065) |
| OCert | **IN PROGRESS (s5)** | [#1113](../issues/1113) | 
| "Hashing with trivial unit" | <span style="color:red">**TODO**</span> | [#721](../issues/721) | 
| OCert | **IN PROGRESS (s5)** | [#1113](../issues/1113) | 

# Trace Generators

| Trace Generator | Status | Issue |
| ----- | ------ | ----- |
| LEDGER STS | DONE |
| CHAIN STS | DONE | [#1064](../issues/1064) [#1065](../issues/1065) |

# Properties

| STS | Property | Status | Issue |
| ---------- | ------ | --------------- | ------- |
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
| NEWEPOCH | rewardDecreaseEqualsTreasuryRewardPot | **IN PROGRESS (s5)** wire up existing prop  | [#1134](../issues/1134) |
| NEWEPOCH | circulationDepositsInvariant | **IN PROGRESS (s5)** wire up existing prop | [#1135](../issues/1135) |
| POOLREAP | removedAfterPoolreap | **IN PROGRESS (s5)** wire up existing prop  | [#878](../issues/878) |
| POOLREAP | nonNegativeDeposits | **IN PROGRESS (s5)** wire up existing prop | [#1136](../issues/1136) |
| POOLREAP | constantSumPots | **IN PROGRESS (s5)** wire up existing prop | [#1137](../issues/1137) |
| "Multi sig" | | DONE | [#499](../issues/499) |
| "Overlay schedule" | |  **IN PROGRESS (s5)** | [#779](../issues/779) |
| "Ocerts and KES" | |  **IN PROGRESS (s5)** | [#1122](../issues/1122) |
| "Epoch transtitions" | | **TODO** | [#1116](../issues/1116) |

