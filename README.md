# Ethernaut Writeups 📓

My learning diary working through [OpenZeppelin's Ethernaut](https://ethernaut.openzeppelin.com/) — how I broke each level, where I got stuck, and what actually clicked.

They're notes I write for future-me: the dead ends I hit, the dumb console errors, the moment the vulnerability finally made sense, and the bug class it maps to in real contracts. If they're useful to anyone else, bonus. 🙂

## Why this exists

I'm learning smart-contract security from the ground up, and writing things down is how I make them stick. Ethernaut is a guided wargame — the levels are well-known and hand-holdy — so this is very much an **on-ramp**, not proof I can find novel bugs. Think of it as step one: Ethernaut → harder unguided stuff later. The value here is the reasoning and the "how I think through a contract," not the fact that I cleared a tutorial.

## How I write these

Rough template I've settled into, so the entries stay consistent:

- **What confused me** — the plumbing/tooling stuff that tripped me before the actual puzzle did
- **Where I got stuck** — the failed attempts, kept in on purpose
- **The solve** — the actual working steps
- **🔖 lookup** — a reference block for anything I had to research and don't want to re-learn (e.g. web3.js call conventions)
- **The thing I want to remember** — the underlying bug class and its real-world echo

## Stack / tools

Solidity · the Ethernaut browser console (web3.js) · MetaMask · a testnet and a faucet.

---

*Working through it one level at a time. If you spot something I got wrong, I'd genuinely like to know — I'm here to learn.*
