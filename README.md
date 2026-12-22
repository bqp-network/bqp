# Bitcoin Quantum Parachute (BQP)

A dormant emergency plan for the quantum transition.

**First public draft.** A proposal for public discussion, not a protocol ready to deploy. Its architecture, parameters and security mechanisms aren't final, and they're offered to the Bitcoin community for critique, testing and independent review.

BQP is a pre-written emergency rule set for Bitcoin that stays switched off unless Bitcoin's signatures are shown to be broken. It doesn't compete with Bitcoin's consensus process: it's a fallback in case that break arrives before that process finishes, for the coins that haven't moved by then. Like a parachute, it's packed in advance in the hope that it's never used.

## Read the paper

- PDF: [`paper/BQP-v1.0.pdf`](paper/BQP-v1.0.pdf), version 1, 21 December 2026
- Website: https://bqp.network
- Discussion: [Delving Bitcoin](https://delvingbitcoin.org/t/bitcoin-quantum-parachute-bqp-a-dormant-emergency-plan-for-the-quantum-transition/3958)

## How it would work

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="paper/figures/bqp-flow-dark.png">
  <img src="paper/figures/bqp-flow-light.png" width="100%" alt="BQP flow. Register within a year: a wallet adds a second key, timestamped in Bitcoin, and no coins move. If a break is shown first, the red button (a spent canary, or a two-thirds vote of the signers on evidence) switches on the protection rule: spends need two signatures, and exposed coins not registered in time freeze. The green button follows once mining is back or a year has passed, and the signers' powers end for good. If Bitcoin's permanent upgrade arrives first, the white button: the signers stand down and receipts are archived.">
</picture>

1. **Register, in the first twelve months.** A wallet creates a second key with SLH-DSA, the hash-based signature NIST standardised in FIPS 205. It derives the key from the existing seed phrase by a route of its own that passes through none of the wallet's ordinary keys, so there are no new words to back up. The address's current key then signs a short BIP-322 statement: "coins at this address also answer to this second key." Only a salted hash of that record is timestamped with OpenTimestamps and anchored in a Bitcoin block, and the owner keeps an encrypted receipt. No coin moves, the holder pays no fee, and nothing about the owner is written to the chain. For a coin whose key has already been seen, the wallet first suggests moving it to a fresh hashed address and registering that one instead; the move costs a fee and is visible on the chain.
2. **The window.** It hasn't opened yet. It starts only after the audit and the public launch, once published readiness thresholds are met, for example the share of wallets, hardware devices and custodians that support registration. It lasts twelve months, about 52,600 blocks, and if a trigger comes while it's open, it ends at the Q-Day block. A registration anchored before its key is first seen on the chain, and before the Q-Day block, keeps full standing even after the window.
3. **Red button, only in an emergency.** Protection switches on in one of two ways. The first is a canary: bitcoin sent as an open bounty to public keys that nobody holds, which moves only if someone computes a private key from a public key. Every node running the software checks that signature itself, with no vote. The second is a vote of two-thirds of the emergency signers on evidence anyone can check, which counts only once there are at least ten signers. That vote is provisional: the rule becomes permanent only through a second vote of two-thirds of the members, at least 144 blocks after the first, and without it the hold ends after 432 blocks. The canary has no such stage.
4. **What changes when it's on.** Existing coins move only with a second, post-quantum signature. A coin whose key was never seen on the chain stays spendable by its owner through a commit route. A coin whose key is exposed and that wasn't registered in time is frozen where it sits. It's never confiscated, burned or handed to anyone else, and only a quantum-resistant proof of ownership, once consensus adopts one, can release it. Early pay-to-public-key coins, including those attributed to Satoshi, have no known way out: no ownership proof exists for them today, so they freeze unless they were registered in the window. Nothing anchored after the Q-Day block counts as registered before the crisis. Every node computes that block the same way, 30 to 44 days before the trigger.
5. **Where the extra data goes.** Second signatures, receipts and timestamp proofs travel in a separate data area, tied to each block by a commitment in its coinbase transaction, so old nodes still receive a base block that is valid under today's rules. An SLH-DSA-128s signature is 7,856 bytes. The area's size cap isn't chosen yet: the aim is to keep capacity as close to today's as nodes can carry, and tests on a test network decide the size.
6. **Green and white buttons.** The signers can trigger the rule, but they can't move, take or selectively freeze coins, and validation never passes through them. Their emergency powers end for good once independent mining is back to strength, and after one year in any case. The protection stays. When Bitcoin's own post-quantum upgrade is live, the signers stand down. If that comes before any break, the emergency code is retired unused.

Enforcement could come from mining pools (the preferred path), from economic nodes, with a chain split until pools follow, or, only if the protected chain can't keep going, from an emergency hard fork. The first two paths don't depend on the third, and BQP can be adopted without it. The third path and its chain lock are sketches.

## What BQP is not

- Not a token or a custody service. BQP issues no token and takes custody of nothing. No one needs your seed phrase or private key to register, and any site or tool that asks for one is a fraud.
- Not open yet. The registration window starts only after the audit and the public launch.
- Not protection today. Registration alone protects no coin under today's rules. Protection begins only when the emergency rule is switched on.
- Not a replacement for BIP-360, BIP-361 or the post-quantum BIPs that Bitcoin Core contributors aim to publish by the end of January 2027. It covers the years between today and the day those upgrades are activated and adopted.
- Not ready to deploy. Every number in the paper is a starting point for review.

## Related work

BQP reuses other people's work. The registration format is designed to follow the PACT construction (Paradigm, May 2026) and adds one field, the second key, so a spend needs two signatures and no proof system. Compatibility still has to be shown in a working prototype. Project Eleven's yellowpages links a Bitcoin address to new post-quantum keys in a registry; BQP anchors the same link in Bitcoin itself, enforced by nodes after activation. The commit route for never-exposed coins and the quantum canary come from Tadge Dryja's commit/reveal proposal with its proof of quantum computer, and the canary also from BitMEX Research's canary fund. The dormant-rule concept and the choice of a hash-based signature come from Matt Corallo. The freeze follows the principle of BIP-361, made dormant and triggered by evidence instead of by date. BIP-360 and the Core contributors' Waystone design are the destination for coins once they're active.

If I've missed or misdescribed anyone's work, please say so.

## What I'd most like feedback on

1. Should the registration specification be published and reviewed on its own, as an Applications-layer standard, separate from the emergency rules?
2. Should the signers' vote exist at all, or only the canary? Can a break that nobody demonstrates be recognised without named signers?
3. How big can the second-signature area be, given that a delay on the commit route's waiting path can become a theft?
4. Is a freeze with no end date acceptable while the proof of ownership that would release frozen coins is still research?
5. Should a dormant rule include an emergency hard fork at all?
6. What happens to Lightning channels, vaults and other pre-signed transactions, case by case?

"This can't work because..." is a useful answer too.

## How to help

Any kind of feedback is welcome, short or long, friendly or not.

- To discuss the design, reply in the Delving Bitcoin thread linked at the top.
- For mistakes, broken links or missing prior work, open an [issue](../../issues).
- If you build wallets or libraries, tell me what the registration step would cost you to support.
- If you're a cryptographer, the key derivation, the canary key construction and the SLH-DSA implementation all need review.
- If you mine or run a node, tell me what you'd need to see before running software like this.
- If you'd like to work on part of it, write to ali.mizani@bqp.network.

## Status

As of December 2026 an early prototype exists: a registration tool with its draft standard, a model of the emergency rule with a table of scenarios, and a test harness. Work on the node patch begins after the first round of feedback on this design. The prototype hasn't been published or independently reviewed. It will be published at bqp.network for independent review and audit. There's no funder yet, and no written commitment from any wallet maker, mining pool or custodian.

The paper's next steps: publish the registration specification as an Applications-layer standard; write the emergency rules as one or more consensus-layer proposals; draft the signers' charter outside the BIP process; build a reference implementation and test it across several wallets; release an open-source wallet module; analyse pre-signed contracts and Lightning with their implementers; run public drills and publish a readiness dashboard; fund the supporting pieces; commission independent audits; and name the launch block only once the audits are done and the readiness thresholds are met. Specifications and code are to carry open licences that BIP 3 accepts.

## Licence

The paper, its figures and this README are shared under [CC BY 4.0](LICENSE). You're welcome to share, translate or build on them. Please keep a short credit with them, for example:

[*Bitcoin Quantum Parachute (BQP)*](https://github.com/bqp-network/bqp), version 1, by [Ali Mizani Oskui](https://alimizani.com/) and [BQP Network](https://bqp.network), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Contact

ali.mizani@bqp.network · [bqp.network](https://bqp.network)
