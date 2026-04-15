# `contract-v3/daml/OtcDeal.daml` — Non-Custodial Propose-Match OTC (v4)

## Architecture Overview

V4 fundamentally restructures the OTC contract from a custodial taker-executes model to a
non-custodial admin-matches model, while complying with Featured App Marker Guidance.

| Dimension | v3 (Old) | **v4 (New)** |
|-----------|----------|-------------|
| Custody | Token escrowed to admin | **No escrow — intent-only proposals** |
| Settlement | Taker calls `TakeDeal` | **Admin calls `MatchSellToken` / `MatchSellCc`** |
| Buyer | Fixed `taker : Party` | **`taker : Optional Party` (private or public)** |
| FA Rewards | Manual `FeaturedAppRight_CreateActivityMarker` on CC | **`provider = admin` + `TransferContext.featuredAppRight` (Splice `issueRewards` creates markers; no extra app choice)** |
| Fee Model | CC-side only | **Dual-side: both Token and CC outgoing assets** |
| Visibility | Taker needs `AmuletRules` (fails 404) | **Admin has full DSO visibility** |

## Why This Change

1. **CONTRACT_NOT_FOUND (404)**: Taker nodes cannot see DSO-level contracts (`AmuletRules`,
   `OpenMiningRound`). Moving settlement to Admin resolves this — Admin runs on the validator
   node with full visibility.

2. **FA compliance**: The OTC contract does **not** call `FeaturedAppRight_CreateActivityMarker`
   on top of CC transfers (avoids stacking markers). For Featured App attribution on CC legs,
   Admin passes `featuredAppRightCid : Optional (ContractId FeaturedAppRight)` into
   `MatchSellToken` / `MatchSellCc`. When `Some cid` is supplied and `transfer.provider` equals
   that right’s `provider` (the platform admin), Splice `AmuletRules_Transfer` → `issueRewards`
   creates `FeaturedAppActivityMarker` as designed; DSO automation converts markers to
   `AppRewardCoupon`. Pass `None` if no FA right is configured (no FA markers from that transfer).

3. **Gas Efficiency**: No escrow means no pre-transfer of tokens to admin. One fewer on-chain
   transaction per trade.

## Template Structure

```
DealConfig                       <- Admin global config (feeRate only)
|   +-- UpdateDealConfig         <- Admin can change feeRate anytime
|
+-- MatchService                 <- Singleton, created once at deploy
|   +-- MatchSellToken           <- nonconsuming: Maker sells Token for CC (+ optional FA context)
|   +-- MatchSellCc              <- nonconsuming: Maker sells CC for Token (+ optional FA context)
|
+-- SellTokenProposal            <- Maker intent: sell Token, want CC
|   +-- WithdrawSellTokenProposal   <- Maker cancels
|   +-- ArchiveSellTokenProposal    <- Admin prunes stale order
|   +-- ExecuteSellTokenLeg         <- Admin triggers token transfer (consuming, gains {maker} auth)
|
+-- SellCcProposal               <- Maker intent: sell CC, want Token
|   +-- WithdrawSellCcProposal      <- Maker cancels
|   +-- ArchiveSellCcProposal       <- Admin prunes stale order
|   +-- ExecuteSellCcLeg            <- Admin triggers CC transfer (consuming, gains {maker} auth)
|
+-- TakeTokenRequest             <- Taker intent: buy Token with CC
|   +-- WithdrawTakeTokenRequest    <- Taker cancels
|   +-- ExecuteTakeCcLeg            <- Admin triggers CC transfer (consuming, gains {taker} auth)
|
+-- TakeCcRequest                <- Taker intent: buy CC with Token
|   +-- WithdrawTakeCcRequest       <- Taker cancels
|   +-- ExecuteTakeTokenLeg         <- Admin triggers token transfer (consuming, gains {taker} auth)
|
+-- DealRecord                   <- On-chain trade receipt (with dual fees)
```

## Fee Model (Dual-Side)

`DealConfig.feeRate` (e.g. `0.01` = 1%) is deducted from **both sides' outgoing assets**.

Example: Sell 1 cBTC for 100 CC, feeRate = 1%:

| Party | Sends | Receives | Fee Paid |
|-------|-------|----------|----------|
| Maker | 1 cBTC | 99 CC | 0.01 cBTC |
| Taker | 100 CC | 0.99 cBTC | 1 CC |
| Admin | — | 0.01 cBTC + 1 CC | — |

When `feeRate = 0`: all assets transfer directly, no fee calls.

### Token Fee Implementation

CIP-0056 `Transfer` supports single `receiver` per call, so two sequential
`TransferFactory_Transfer` calls are needed:

1. `sender -> counterparty` with `amount = total * (1 - feeRate)` — returns `senderChangeCids`
2. `sender -> admin` with `amount = total * feeRate` using change from step 1

The `executeTokenTransferWithFee` helper encapsulates this logic.

### CC Fee Implementation

`AmuletRules_Transfer` natively supports multi-output via the `outputs` array:
```
outputs = [
  TransferOutput { receiver = counterparty, amount = netAmount },
  TransferOutput { receiver = admin, amount = feeAmount }
]
```

## Featured App context (`featuredAppRightCid`)

`MatchSellToken` and `MatchSellCc` take `featuredAppRightCid : Optional (ContractId FeaturedAppRight)`.

- **`Some cid`**: `amuletTransferContext openMiningRound cid` is used. The ledger checks that
  `FeaturedAppRight.provider == transfer.provider` (admin). Then Splice may emit activity markers
  from the CC leg only through `issueRewards` (not via a second OTC choice).
- **`None`**: Same as omitting the right — CC transfer still settles; no FA markers from that path.

The DSO must have granted `FeaturedAppRight` to the admin (provider) party (e.g. DevNet:
`AmuletRules_DevNet_FeatureApp`).

## Trade Flows

### Scenario A: Maker Sells cBTC for CC

```
1. Maker creates SellTokenProposal {holdingCid, offerAmount=1, targetCcAmount=100}
   (intent only — cBTC stays in maker's holding)
2. Taker creates TakeTokenRequest {sellProposalCid, amuletInputs}
   (declares CC to pay — not locked)
3. Admin calls MatchSellToken on MatchService:
   a. exercise SellTokenProposal.ExecuteSellTokenLeg (consuming, gains {maker} auth)
      -> Token: maker -> taker (0.99 cBTC) + maker -> admin (0.01 cBTC fee)
   b. exercise TakeTokenRequest.ExecuteTakeCcLeg (consuming, gains {taker} auth)
      -> CC: taker -> maker (99 CC) + taker -> admin (1 CC fee)
         via AmuletRules_Transfer with provider=admin
   c. Creates DealRecord
```

### Scenario B: Maker Sells CC for cBTC

```
1. Maker creates SellCcProposal {amuletInputs, offerCcAmount=100, requestedAmount=1}
   (CC inputs declared — not locked)
2. Taker creates TakeCcRequest {sellProposalCid, holdingCid, transferFactoryCid}
   (declares cBTC to pay)
3. Admin calls MatchSellCc on MatchService:
   a. exercise TakeCcRequest.ExecuteTakeTokenLeg (consuming, gains {taker} auth)
      -> Token: taker -> maker (0.99 cBTC) + taker -> admin (0.01 cBTC fee)
   b. exercise SellCcProposal.ExecuteSellCcLeg (consuming, gains {maker} auth)
      -> CC: maker -> taker (99 CC) + maker -> admin (1 CC fee)
         via AmuletRules_Transfer with provider=admin
   c. Creates DealRecord
```

## Authorization Cascade

In Daml, `archive` on a contract requires its **signatories'** authorization. A choice body only
has the authorizations of the enclosing contract's signatories + the choice's controller. To
transfer or archive a maker-signed or taker-signed contract from an admin-controlled `MatchService`,
we use **consuming choices on each Proposal/Request** that the admin exercises. This "cascades"
the signatory auth into the match transaction.

```
MatchService signatory = {admin}, controller = {admin}
  -> exercise SellTokenProposal.ExecuteSellTokenLeg (consuming)
     signatory = {maker}, controller = {admin}
     -> body auth = {maker, admin}
     -> TransferFactory_Transfer(sender=maker) ok
     -> contract consumed (archived) automatically
  -> exercise TakeTokenRequest.ExecuteTakeCcLeg (consuming)
     signatory = {taker}, controller = {admin}
     -> body auth = {taker, admin}
     -> AmuletRules_Transfer(sender=taker, provider=admin) ok
     -> contract consumed automatically
  -> create DealRecord signatory = {admin} ok
```

For MatchSellCc the cascade is reversed:
```
  -> exercise TakeCcRequest.ExecuteTakeTokenLeg (consuming)
     -> body auth = {taker, admin} -> TransferFactory_Transfer(sender=taker) ok
  -> exercise SellCcProposal.ExecuteSellCcLeg (consuming)
     -> body auth = {maker, admin} -> AmuletRules_Transfer(sender=maker, provider=admin) ok
```

## Choice Reference

### MatchService

| Choice | Controller | Description |
|--------|-----------|-------------|
| `MatchSellToken` | `admin` | Atomic swap + dual fees; `featuredAppRightCid` optional for FA context on CC leg |
| `MatchSellCc` | `admin` | Atomic swap + dual fees; `featuredAppRightCid` optional for FA context on CC leg |

### Proposals & Requests

| Template | Choice | Controller | Description |
|----------|--------|-----------|-------------|
| `SellTokenProposal` | `WithdrawSellTokenProposal` | `maker` | Maker cancels intent |
| `SellTokenProposal` | `ArchiveSellTokenProposal` | `admin` | Admin cleans up stale order |
| `SellTokenProposal` | `ExecuteSellTokenLeg` | `admin` | Consuming: token transfer + fee (gains {maker} auth) |
| `SellCcProposal` | `WithdrawSellCcProposal` | `maker` | Maker cancels intent |
| `SellCcProposal` | `ArchiveSellCcProposal` | `admin` | Admin cleans up stale order |
| `SellCcProposal` | `ExecuteSellCcLeg` | `admin` | Consuming: CC transfer + fee (gains {maker} auth) |
| `TakeTokenRequest` | `WithdrawTakeTokenRequest` | `taker` | Taker cancels before match |
| `TakeTokenRequest` | `ExecuteTakeCcLeg` | `admin` | Consuming: CC transfer + fee (gains {taker} auth) |
| `TakeCcRequest` | `WithdrawTakeCcRequest` | `taker` | Taker cancels before match |
| `TakeCcRequest` | `ExecuteTakeTokenLeg` | `admin` | Consuming: token transfer + fee (gains {taker} auth) |

## Safety Guarantees

1. **Atomicity**: All transfers execute in a single Daml transaction. Any failure rolls back everything.
2. **No Escrow Risk**: Assets remain in user holdings until match — no permanent lock-up risk.
3. **Dead Order Handling**: If a maker spends their asset before match, the `MatchTrade` will fail
   at the `fetch` / `assertMsg` step. Admin can then `ArchiveXxxProposal` to clean up.
4. **Expiry Enforcement**: `MatchSellToken` / `MatchSellCc` validate `now <= proposal.validUntil`.
5. **Private Deals**: When `taker = Some party`, only that party's request can be matched.
   When `taker = None`, any taker can create a request (public order book mode).
6. **FA path**: Optional `FeaturedAppRight` in `TransferContext` + `provider = admin`; no duplicate
   `CreateActivityMarker` from application code on the same CC transfer.
