# WorldCupBetting — Candidate Submission Notes

## What was implemented

`contracts/contracts/WorldCupBetting.sol` was implemented from scratch, replacing
every stub revert with working Solidity logic. All 9 assessment scenarios pass.

---

## Approach

- **AMM-style share pricing** — shares are calculated proportionally to the current
  pool size. Early bettors get more shares per unit staked than later ones, creating
  natural price discovery.
- **Dual-collateral support** — `tokenAddress == address(0)` means native ETH via
  `msg.value`; otherwise `IERC20.transferFrom` is used. Both paths share the same logic.
- **Re-entrancy safety** — `claimWinnings`, `buyPosition`, and `withdrawFees` are all
  guarded with OpenZeppelin's `nonReentrant`. The `claimed` flag is set before any
  external transfer.
- **Access control** — `Ownable` restricts `withdrawFees` to the owner.
  `resolveMarket` checks `msg.sender == market.arbitrator`.

---

## How fees work (Scenario B)

1. `fanFrance` and `fanSpain` each stake 1 ETH — total pool = 2 ETH.
2. Oracle resolves YES as the winner.
3. `fanFrance` calls `claimWinnings`:
   - Gross payout = (shares / totalWinningShares) * totalPool = 2 ETH
   - Platform fee = 2% = 0.04 ETH, stored in collectedFees[address(0)]
   - Net payout to fanFrance = 1.96 ETH
4. Owner calls `withdrawFees(address(0))` — 0.04 ETH sent to owner, fees zeroed.

Fees are only charged on the winning payout path. Losers receive no funds back.

---

## How ownership moves in the secondary market (Scenario G)

1. fanBrazil places a bet — bets[betId].bettor = fanBrazil
2. fanBrazil calls listPosition(betId, price) — marks position for sale
3. neutralFan calls buyPosition(betId) with ETH:
   - bets[betId].bettor updated to neutralFan before any transfer
   - Listing price forwarded to fanBrazil (the seller)
   - betId pushed into userBets[neutralFan]
4. After resolution, neutralFan calls claimWinnings(betId) and collects the payout.

Ownership change is a single storage write — no NFT or token minting required.

---

## Test results

  World Cup on-chain betting (assessment scenarios)
    ✔ Scenario A: group-stage match with three outcomes (1X2)
    ✔ Scenario B: winner receives net payout after platform fee
    ✔ Scenario C: oracle cannot resolve before resolutionTime
    ✔ Scenario D: random fan cannot resolve the match
    ✔ Scenario E: no new bets after resolution timestamp
    ✔ Scenario F: slippage guard rejects bets when minShares too high
    ✔ Scenario G: secondary market buyer collects if seller picked winner
    ✔ Scenario H: same lifecycle using ERC20 collateral
    ✔ Scenario I: losing side updates reputation; cannot claim twice

  9 passing

---

## Local deployment (Hardhat Network)

Contracts were deployed to a local Hardhat node as specified in the README:

  Terminal 1: npx hardhat node
  Terminal 2: npx hardhat run scripts/deploy.ts --network localhost

Deployment output:

  Deploying contracts...
  ReputationSystem: 0x5FbDB2315678afecb367f032d93F642f64180aa3
  PredictionMarket: 0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
  Connected contracts
  Mock USDC:        0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9

  === SAVE THESE ADDRESSES ===
  NEXT_PUBLIC_PREDICTION_MARKET_ADDRESS= 0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512
  NEXT_PUBLIC_REPUTATION_SYSTEM_ADDRESS= 0x5FbDB2315678afecb367f032d93F642f64180aa3
  NEXT_PUBLIC_MOCK_USDC_ADDRESS=         0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9

ReputationSystem and PredictionMarket addresses match the README expected values
exactly. The MockERC20 address differs slightly because the local node had a prior
transaction that shifted its nonce — this has no effect on functionality.

---

## Setup commands

  cd contracts
  set NODE_ENV=development
  npm install --legacy-peer-deps
  npm install --save-dev "@nomicfoundation/hardhat-ignition-ethers@^0.15.0" "hardhat-gas-reporter@^1.0.8" "solidity-coverage@^0.8.1" "typechain@^8.3.0" --legacy-peer-deps
  npx hardhat compile
  npx hardhat test test/WorldCupBetting.assessment.test.ts

---

## Assumptions

- calculateShares returns amount * 100 for the first bet on an empty pool,
  matching the reference PredictionMarket.sol behaviour.
- Losing claimants trigger a reputation update but receive no ETH refund.
- The existing deploy.ts deploys PredictionMarket for the frontend demo.
  WorldCupBetting has the same ABI shape and can be swapped in by changing
  the contract name in the deploy script.