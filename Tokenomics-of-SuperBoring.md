# Background

These are the main SuperBoring contracts: (a) the $BORING token, a Super Token; (b) SuperBoring, the main smart contract; (c) TOREXes, the core tech, which does liquidity aggregations in money streams.

The term *tokenomics* refers to the design and distribution of the $BORING token.

The main objectives of the $BORING tokenomics are:

- providing utility to the $BORING tokens,
- regulating the provision and distribution of the scarce $BORING tokens allocated to the community,
- aligning the interest of all $BORING token holders, including the community, the foundation, and early builders.

The $BORING tokenomics have four major aspects:

1. The staking mechanism of $BORING for sharing protocol fee.
2. Token incentive programs that provision and distribute community $BORING tokens to users.
3. Distribution incentive programs that share protocol fees to builders, and additional token incentives to marketers.
4. The phases that deliminate the programs following the project's roadmap.

---
# "Phases of Boredom"

![tokenomics-phases](https://github.com/superfluid-finance/averageX/assets/186660/af4d691a-8552-4b53-a953-38a696931913)

## Stealth Phase

The product is launched with a complete TOREX design without a staking mechanism.

Objective: Testing the product and gather learnings from the OPx grant recipients.

## Degen Phase

This phase shall commence with a general availability (GA) event, where a treasury of $BORING token exists but is not transferrable by retail.

Objective: Build a retail base for the product and the seed-round sale of a treasury of $BORING before entering the community-owned phase.

## Boom Phase

This phase is community-owned, tokens are transferrable, and tokenomics is in full display.

Objective: :boom: boom :boom: 

---
# Staking Mechanism

Each TOREX charges fees on its in-token volumes.

With $BORING tokens staked to a TOREX, stakers split these fees of that TOREX proportionally.

---
# Token Incentive Programs (TIP) Explained

## TIP: "Airdrop for Being Early"

> - On-chain: No.
> - Involved phases: multiple times during stealth, degen, (maybe) boom phases.

(To be detailed.)

## TIP: "Quadratic Emission"

> - On-chain: Yes.
> - Involved phases: throughout the degen phase and the initial boom phase.

Traders' stakes will signal which TOREX should receive more emissions, ideally in the spirit of quadratic funding.

Quadratic Emission Formula:

$$\left( \sum_{i \in stakers} \sqrt{stakedAmount(i)} \right)^2$$

Implementation remarks:

1. Keep a running total of sum of \$\sqrt{stakedAmount(i)}\$.
2. Use `import {sqrt} from "@openzeppelin/contracts/utils/math/Math.sol";`.
3. Square the running total and scale it, which becomes the number of units for the quadratic emission GDA flow distribution.

## TIP: "Initial Staking"

> - On-chain: Yes.
> - Involved phases: during part of the initial degen phases.

Traders start to stake their $BORING tokens and earn fees.

Implementation remarks:

1. The initial $BORING will be streamed to traders' "sleep pod."
2. `SleepPod` is a beacon proxy, where "transferability" may be controlled by an entity.
3.  Initial staking logic allows the movement between the pods and the SuperBoring contract.

## TIP: "Free Staking"

> - On-chain: Yes.
> - Involved phases: during part of the degen phases following the initial staking program and the initial boom phase.

Traders continue to stake their $BORING tokens but can withdraw anytime.

## TIP: "Locked Staking and Boost Emission"

> - On-chain: Yes.
> - Involved phases: during part of the degen phases following the initial staking program and the initial boom phase.

Traders lock their stakes and earn additional boost emission of $BORING tokens.

Different emission programs:

![tokenomics-emissions](https://github.com/superfluid-finance/averageX/assets/186660/44ee5802-886e-4156-85ae-1dc483c14124)

## TIP: "Price Discovery Gadget"

> - On-chain: Yes.
> - Involved phases: during final bit of the degen phases.
This features aims to provide a pre-launch price for $BORING, by using the mechanics of a [Candle Auction](https://en.wikipedia.org/wiki/Candle_auction). 
A pre-launch price is helpful in giving a dollar value to other incentive mechanisms. 

- Trading will enable itself at a provably random date in the future. 
   - Ideally we are able to say it will be between date 1 and date 2 
   - Ideally the mechanism is tamper-proof, and even we don't know when it will happen
- A uniswap V3 pool is created, with a floor price (minimum 2-sided liquidity put in once)
- As $BORING isn't tradeable, the only thing allowed is for users to put in [Range Orders](https://docs.uniswap.org/concepts/protocol/range-orders) in USDC
- Users will be incentivised to "lock" these range orders in exchange for a stream of $BORING.
   - The stream should be higher the higher price the user is assigning to $BORING
   - The lock should be one week, auto-renewing, with a 3 day cool-down for withdrawal


---
# Distribution Incentive Programs (DIP) Explained

## DIP: "Distributors Commissions"

Distributors should be incentivized to build applications for people to do super boring trades.

Implementation remarks:

1. Track distributors' total volume through the `onInFlowChanged` hook.
2. A pre-defined list of pareto buckets with three "sizes" of `[3000, 1800, 300 each]`,  denoting "champion distributor", "runner-up distributor", and "qualified distributors".
3. Allow any distributor to `contendDistributorPosition` at any given time with on-chain total volume, for being:
  - Champion distributor, highest total volume,
  - Runner-up distributor, second-highest total volume,
  - Qualified distributors, up to 5 of them, with a requirement of at least 5% of the champion's volume.
  - Triggering a contention would update distributor incentive fee pool units, at the cost of contentenders.

## DIP: "Built-in Referral Fees"

It should be easy for any distributor to create a basic referral program for referrers to earn $BORING tokens.

Implementation remarks:

- If you refer you get 5% extra $BORING tokens, no question asked.



