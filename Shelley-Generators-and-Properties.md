# S7 (**COMPLETED**)

## Epoch Transitions (DONE!)

DONE [#1116](../issues/1116)

Now that we are producing chains that span multiple epochs - we are encountering the next layer of predicate failures that need to be resolved. This is because Epoch Boundaries place much higher demands on the generators to produce valid chain data. As we resolve these issues, the possibility remains that we find actual bugs in the Spec related to computing the Epoch boundary.

### Predicate failures

Particulary, these are the remaining Predicate failures (although it is possible that a few more arise as we solve these):

* DONE [#1212](../issues/1212) StakePoolNotRegisteredOnKey
* DONE [#1211](../issues/1211) ValueNotConserved
* DONE [#1213](../issues/1213) UnexpectedDepositPot
* DONE [#1214](../issues/1214) WithdrawalsNotInRewards

### Miscellaneous

* DONE [#1215](../issues/1215) classify traces to ensure presence of Epoch Boundaries
* DONE [#868](../issues/868) Generate multiple certs per Tx
* DONE [#876](../issues/876) Incorporate non-trivial transaction fees in transaction generation
* DONE [#1230](../issues/1230) Restructure STS's to avoid fall-through transition rules
* **DONE** make Debug.tracing/info logging configurable [#1077](../issues/1077)
* **DONE - low priority** [#1229](../issues/1229)  Unify/abstract the variety of key spaces used in Shelley generators
* **DONE - low priority** test or discard this property `circulationDepositInvariant` [#1135](../issues/1135)

# In Progress - S12

* **TODO NB** [#1251](../issues/1251) Poor test performance

# Remaining work - S13

* **TODO** [#721](../issues/721) Hashing with trivial unit 
* **TODO NB** run all property tests with increased Trace Lengths (to achieve stronger assurance)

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
| Update Proposals | DONE (s6) | [#1111](../issues/1111) (add explicit epochs) |
| **Tx** |  |
| Inputs | DONE |
| Single Output | DONE | |
| Multiple Outputs | DONE |  |
| Tx Fees | DONE (s6/s7) | [#876](../issues/876) |
| Multi-sig | DONE |  |
| Certificate | DONE | |
| Multiple Certificates |  DONE (s5/s6/s7) | [#868](../issues/868) |
| Withdrawals |  DONE (s5) | [#874](../issues/874) |
| Updates | DONE (s5/s6)| [#1114](../issues/1114) |
| **Block** | DONE | [#1065](../issues/1065) |
| OCert |DONE (s5) | [#1113](../issues/1113) | 

# Trace Generators

| Trace Generator | Status | Issue |
| ----- | ------ | ----- |
| LEDGER STS | DONE |
| CHAIN STS | DONE | [#1064](../issues/1064) [#1065](../issues/1065) [#1185](../issues/1185) [#1180](../issues/1180)|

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
| NEWEPOCH | rewardDecreaseEqualsTreasuryRewardPot | DONE (s5) | [#1134](../issues/1134) |
| NEWEPOCH | circulationDepositsInvariant | DONE (s5) | [#1135](../issues/1135) |
| POOLREAP | removedAfterPoolreap | DONE (s5)  | [#878](../issues/878) |
| POOLREAP | nonNegativeDeposits | DONE (s5) | [#1136](../issues/1136) |
| POOLREAP | constantSumPots | DONE (s5) | [#1137](../issues/1137) |
| "Multi sig" | | DONE | [#499](../issues/499) |
| "Overlay schedule" | |  DONE (s5/s6) | [#779](../issues/779) |
| "Ocerts and KES" | |  DONE (s5/s6) | [#1122](../issues/1122) [#1173](../issues/1173)|