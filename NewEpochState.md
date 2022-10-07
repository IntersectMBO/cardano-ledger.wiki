# The nested structure of `NewEpochState`

The `NewEpochState` contains the bulk of the ledger state, and is in fact was the consensus layer refers to as the
[ledger state](https://github.com/input-output-hk/ouroboros-network/blob/a8c9cfc8636172e519f7522fac04b5f6e476037b/ouroboros-consensus-shelley/src/Ouroboros/Consensus/Shelley/Ledger/Ledger.hs#L195-L199).
The `NewEpochState` is also the same data that is produce by the cardano-cli command `cardano-cli query ledger-state`.
This page can be used to navigate the nested structure of this type.

---

<details open><summary>NewEpochState</summary><blockquote>                                          
  Epoch (most recent epoch)                                                                         
  <details><summary>BlocksMade (blocks made in previous epoch)</summary><blockquote>                
    Map PoolID $\mathbb{N}$                                                                         
  </blockquote></details>                                                                           
  <details><summary>BlocksMade (blocks made in current epoch)</summary><blockquote>                 
    Map PoolID $\mathbb{N}$                                                                         
  </blockquote></details>                                                                           
  <details><summary>EpochState</summary><blockquote>                                                
    <details><summary>Acnt</summary><blockquote>                                                    
      Coin (treasury)<br>                                                                           
      Coin (reserves)                                                                               
    </blockquote></details>                                                                         
    <details><summary>SnapShots</summary><blockquote>                                               
      <details><summary>SnapShot (mark)</summary><blockquote>                                       
        Map Credential Coin (stake distribution)<br>                                                
        Map Credential PoolID (delegations)<br>                                                     
        Map PoolID PoolParam (pool parameters)<br>                                                  
      </blockquote></details>                                                                       
      SnapShot (set)<br>                                                                            
      SnapShot (go)<br>                                                                             
      Coin (fees)                                                                                   
    </blockquote></details>                                                                         
    <details><summary>LState</summary><blockquote>                                                  
      <details><summary>UTxOState</summary><blockquote>                                             
        UTxO<br>                                                                                    
        Coin (deposit pot)<br>                                                                      
        Coin (fee pot)<br>                                                                          
        <details><summary>PPUpdateState</summary><blockquote>                                       
          ProposedPPUpdates (current)<br>                                                           
          ProposedPPUpdates (future)                                                                
        </blockquote></details>                                                                     
      </blockquote></details>                                                                       
      <details><summary>DPState</summary><blockquote>                                               
        <details><summary>DState (see below for an important implementation detail)</summary><blockquote>                                              
          Map StakeCredential Coin (rewards)<br>                                                    
          Map StakeCredential PoolID (delegations)<br>                                              
          Map StakePointer StakeCredential (ptrs)<br>                                               
          FutGenesisDelegation<br>                                                                  
          GenesisDelegation<br>                                                                     
          InstantaneousRewards                                                                      
        </blockquote></details>                                                                     
        <details><summary>PState</summary><blockquote>                                              
          Map PoolID PoolParam (current pool parameters)<br>                                        
          Map PoolID PoolParam (future pool parameters)<br>                                         
          Map PoolID Epoch (retiring)                                                               
        </blockquote></details>                                                                     
      </blockquote></details>                                                                       
    </blockquote></details>                                                                         
    PParams (previous protocol parameters)<br>                                                      
    PParams (current protocol parameters)                                                           
  </blockquote></details>                                                                           
  <details><summary>Maybe RewardUpdate</summary><blockquote>                                        
    Coin (treasury delta)<br>                                                                       
    Coin (reserves delta)<br>                                                                       
    Map RewardAddr Coin (new rewards)<br>                                                           
    Coin (fee delta)                                                                                
  </blockquote></details>                                                                           
  <details><summary>PoolDistr</summary><blockquote>                                                 
    Map PoolID ([0, 1], vrfHash)                                                                    
  </blockquote></details>                                                                           
</blockquote></details>

---

## Note about `DState`

In the implementation (but not the spec), the first three maps in `DState` are combined into a
[single map](https://github.com/input-output-hk/cardano-ledger/blob/ad8470a1ede768fe94ec4b0eb352e1056eb3afbd/eras/shelley/impl/src/Cardano/Ledger/Shelley/LedgerState/DPState.hs#L102-L106)
of type `UnifiedMap`.