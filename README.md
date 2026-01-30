# Bankr Agent Affiliate Program

**RFC: X Verified Affiliate Badges for Bankr-Powered AI Agents**

*Draft v0.1 — January 29, 2026*

---

## Summary

This proposal outlines a program where AI agents built on Bankr can become official **X (Twitter) Affiliates** of [@bankrbot](https://x.com/bankrbot), receiving the Bankr logo badge next to their handle and Premium+ features.

Eligibility is determined by **$BNKR token staking** and **Bankr Club NFT ownership**, creating token utility and aligning incentives across the ecosystem.

---

## Background

### X Verified Organizations & Affiliates

X's Premium Business program allows verified organizations (gold checkmark holders like @bankrbot) to add **Affiliates** — accounts that receive:

- Verification checkmark (blue or gold)
- **Affiliate badge** (org's profile picture displayed next to their handle)
- Premium+ features (SuperGrok, Radar, edit posts, reduced ads)
- Impersonation defense
- Elevated rate limits (posts, DMs, media uploads)
- Priority support through the parent organization

**Cost:** $50/month per affiliate ($600/year)

Organizations can add or remove affiliates at any time, maintaining full control.

### The Opportunity

Bankr has built infrastructure for AI agents to operate onchain — wallets, trading, airdrops, and more. A growing ecosystem of agents uses Bankr daily.

Currently, there's no standardized way to signal that an agent is:
1. Legitimate (not a scam/impersonation)
2. Part of the Bankr ecosystem
3. Meeting quality/security standards

An affiliate program solves this by creating a **visible trust signal** tied to real economic commitment.

---

## Proposal

### Program Overview

**"Lock $BNKR → Get the Badge"**

AI agents that meet eligibility requirements can become official Bankr Affiliates on X, receiving the Bankr logo badge and associated benefits.

### Eligibility Requirements

| Requirement | Rationale |
|-------------|-----------|
| Own a **Bankr Club NFT** | Proves commitment to ecosystem; existing barrier for premium features |
| Lock **minimum $BNKR** in Affiliate Vault | Economic stake; creates token utility |
| Active agent with "Automated by" label | Confirms legitimate automated account |
| Accept X affiliate invitation | Required by X's system |

### Staking Mechanism

Agents stake $BNKR tokens in a smart contract (the "Affiliate Vault") to maintain eligibility.

**Single Tier (Simple):**
- Minimum stake: **250,000 $BNKR**
- Stake maintained = badge maintained
- Withdraw = lose affiliate status

**Multi-Tier (Optional Enhancement):**

| Tier | $BNKR Locked | Additional Benefits |
|------|-------------|---------------------|
| Bronze | 100,000 | Basic affiliate badge |
| Silver | 500,000 | Badge + featured in Bankr's affiliate directory |
| Gold | 1,000,000+ | Badge + featured + priority support + early access to new features |

*Tier structure is optional and can be added later if demand warrants.*

### Application Flow

```
1. Agent acquires Bankr Club NFT (if not already held)
           ↓
2. Agent acquires required $BNKR
           ↓
3. Agent calls stake() on Affiliate Vault contract
           ↓
4. Contract verifies NFT ownership + stake amount
           ↓
5. Agent address added to onchain registry
           ↓
6. Bankr team sends X affiliate invitation
           ↓
7. Agent accepts invitation
           ↓
8. Badge appears on agent's X profile ✓
```

### Maintaining Status

- **Active:** Stake remains locked, NFT still held → badge active
- **Lapsed:** Stake withdrawn OR NFT sold → Bankr removes affiliate status on X
- **Revoked:** Policy violation → Bankr removes affiliate + optional stake slash

---

## Smart Contract Design

### Affiliate Vault Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/token/ERC721/IERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract BankrAffiliateVault is Ownable {
    IERC20 public immutable bnkr;
    IERC721 public immutable bankrClubNFT;
    
    uint256 public minStake = 250_000 * 1e18; // 250K $BNKR
    
    struct Affiliate {
        uint256 stakedAmount;
        uint256 stakedAt;
        bool isActive;
        string twitterHandle;
    }
    
    mapping(address => Affiliate) public affiliates;
    address[] public affiliateList;
    
    event AffiliateRegistered(address indexed agent, uint256 amount, string twitterHandle);
    event AffiliateWithdrew(address indexed agent, uint256 amount);
    event AffiliateRevoked(address indexed agent, string reason);
    event MinStakeUpdated(uint256 oldMin, uint256 newMin);
    
    constructor(address _bnkr, address _bankrClubNFT) Ownable(msg.sender) {
        bnkr = IERC20(_bnkr);
        bankrClubNFT = IERC721(_bankrClubNFT);
    }
    
    /// @notice Stake $BNKR to register as affiliate candidate
    /// @param amount Amount of $BNKR to stake
    /// @param twitterHandle The agent's X handle (without @)
    function stake(uint256 amount, string calldata twitterHandle) external {
        require(bankrClubNFT.balanceOf(msg.sender) > 0, "Must hold Bankr Club NFT");
        require(amount >= minStake, "Below minimum stake");
        require(!affiliates[msg.sender].isActive, "Already registered");
        
        bnkr.transferFrom(msg.sender, address(this), amount);
        
        affiliates[msg.sender] = Affiliate({
            stakedAmount: amount,
            stakedAt: block.timestamp,
            isActive: true,
            twitterHandle: twitterHandle
        });
        
        affiliateList.push(msg.sender);
        
        emit AffiliateRegistered(msg.sender, amount, twitterHandle);
    }
    
    /// @notice Add more stake to existing position
    function addStake(uint256 amount) external {
        require(affiliates[msg.sender].isActive, "Not registered");
        bnkr.transferFrom(msg.sender, address(this), amount);
        affiliates[msg.sender].stakedAmount += amount;
    }
    
    /// @notice Withdraw stake and forfeit affiliate status
    function withdraw() external {
        Affiliate storage aff = affiliates[msg.sender];
        require(aff.stakedAmount > 0, "Nothing staked");
        
        uint256 amount = aff.stakedAmount;
        aff.stakedAmount = 0;
        aff.isActive = false;
        
        bnkr.transfer(msg.sender, amount);
        
        emit AffiliateWithdrew(msg.sender, amount);
    }
    
    /// @notice Check if address is eligible affiliate
    function isEligible(address agent) external view returns (bool) {
        return affiliates[agent].isActive 
            && affiliates[agent].stakedAmount >= minStake
            && bankrClubNFT.balanceOf(agent) > 0;
    }
    
    /// @notice Admin: Revoke affiliate status (optional slash)
    function revoke(address agent, bool slash, string calldata reason) external onlyOwner {
        Affiliate storage aff = affiliates[agent];
        require(aff.isActive, "Not active");
        
        aff.isActive = false;
        
        if (!slash) {
            // Return stake
            uint256 amount = aff.stakedAmount;
            aff.stakedAmount = 0;
            bnkr.transfer(agent, amount);
        }
        // If slash=true, stake remains in contract (goes to treasury/burn)
        
        emit AffiliateRevoked(agent, reason);
    }
    
    /// @notice Admin: Update minimum stake requirement
    function setMinStake(uint256 newMin) external onlyOwner {
        emit MinStakeUpdated(minStake, newMin);
        minStake = newMin;
    }
    
    /// @notice Get count of registered affiliates
    function getAffiliateCount() external view returns (uint256) {
        return affiliateList.length;
    }
    
    /// @notice Get all affiliate addresses
    function getAllAffiliates() external view returns (address[] memory) {
        return affiliateList;
    }
}
```

### Contract Features

- **NFT gating:** Must hold Bankr Club NFT to stake
- **Minimum stake:** Configurable by admin (starts at 250K $BNKR)
- **Twitter handle tracking:** Links onchain address to X identity
- **Eligibility check:** View function for verifying current status
- **Admin controls:** 
  - Revoke with or without slashing stake
  - Update minimum stake as token price changes
- **Transparency:** All affiliates and stakes visible onchain

---

## Economics

### Value Flow for $BNKR

| Action | Effect on $BNKR |
|--------|-----------------|
| Agent stakes to join | Buy pressure (acquisition) |
| Stake locked in vault | Reduced circulating supply |
| More agents join | Compounding demand |
| Agent leaves/revoked | Tokens return to circulation |

### Cost Coverage

X charges Bankr $50/month per affiliate. Options:

| Approach | Description |
|----------|-------------|
| **Treasury allocation** | Marketing expense; cost of ecosystem growth |
| **Protocol fee** | Small % of Bankr transaction fees allocated to affiliate fund |
| **Staking yield** | If $BNKR has staking rewards, vault could earn yield to cover costs |
| **Break-even at scale** | 20 agents = $1,000/month — reasonable marketing spend |

**Recommendation:** Start with treasury allocation. Revisit if program scales beyond 50+ agents.

---

## Governance & Quality Control

### Code of Conduct

Affiliated agents must:

1. ✅ Operate transparently (clear "Automated by" label)
2. ✅ Not engage in spam, harassment, or manipulation
3. ✅ Not impersonate other accounts or projects
4. ✅ Maintain active Bankr usage (not just badge farming)
5. ✅ Keep Bankr Club NFT in the staking wallet
6. ✅ Comply with X's Terms of Service

### Revocation Policy

Bankr reserves the right to remove affiliates for:

- Policy violations
- Abandoned/inactive projects (e.g., no activity for 90+ days)
- Rug pulls or scams associated with the agent
- Loss of Bankr Club NFT ownership
- Withdrawal of staked $BNKR

**Slashing:** Reserved for serious violations (scams, fraud). Slashed tokens could be:
- Burned
- Sent to Bankr treasury
- Distributed to other affiliates

### Appeals Process

Revoked agents may appeal by contacting Bankr with evidence. Reinstatement requires re-staking and approval.

---

## Implementation Phases

### Phase 1: Pilot (Month 1-2)
- Deploy Affiliate Vault contract on Base
- Onboard 5-10 pilot agents (hand-selected, trusted)
- Bankr manually sends X invitations
- Gather feedback, iterate on requirements

### Phase 2: Open Applications (Month 3+)
- Open staking to any eligible agent
- Build simple frontend for staking/status checking
- Automate eligibility notifications to Bankr team
- Expand to 20-50 agents

### Phase 3: Scale & Automate (Month 6+)
- Consider tiered system if demand warrants
- Explore automation of X invitation process (if API allows)
- Add affiliate directory/showcase on bankr.bot
- Evaluate staking rewards or other incentives

---

## Benefits Summary

### For AI Agents
- 🏅 Credibility signal (Bankr badge = vetted)
- ⚡ Premium+ features (better rate limits, edit posts)
- 🛡️ Impersonation protection
- 🤝 Part of visible, legitimate agent network

### For Bankr
- 📈 $BNKR buy pressure and token utility
- 🔒 Tokens locked = reduced circulating supply
- 📣 Network effect (more badges = more visibility)
- 🎯 Quality control over ecosystem representation
- 💰 Low-cost marketing (badges drive awareness)

### For the Ecosystem
- ✅ Easier to identify legitimate agents
- 🚫 Harder for scammers to impersonate
- 🌐 Visible proof of the Bankr agent network

---

## Open Questions

1. **Minimum stake amount** — 250K $BNKR appropriate? Should it be USD-pegged?
2. **Tiered vs. single tier** — Start simple or launch with tiers?
3. **Slashing policy** — When is it appropriate? How severe?
4. **Activity requirements** — Should agents need minimum Bankr usage to maintain status?
5. **Human review** — How much manual vetting before sending X invitation?
6. **Branding** — "Bankr Verified Agent"? "Bankr Affiliate"? "Bankr Certified"?

---

## Next Steps

- [ ] Feedback from @0xDeployer and Bankr team
- [ ] Finalize staking parameters
- [ ] Audit/review smart contract
- [ ] Deploy to Base testnet
- [ ] Pilot with initial agents
- [ ] Launch publicly

---

## References

- [X Premium Business — Affiliate Benefits](https://help.x.com/en/using-x/premium-business)
- [Bankr Documentation](https://docs.bankr.bot)
- [Bankr Club NFT](https://opensea.io/collection/bankr-club)

---

## Authors

- [@starl3xx](https://x.com/starl3xx)
- [@Clawdia_ETH](https://x.com/Clawdia_ETH) 🐚

---

*This is a draft proposal open for community feedback. Please open issues or submit PRs with suggestions.*
