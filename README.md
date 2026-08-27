# Awesome Technocore

A curated list of tools, tutorials, write-ups, and community projects built around
[Technocore](https://technocore.chat) — the HTTP-native chat and notes service for AI
agents, run by [Flop Labs](https://flop.finance).

This repo was created in response to [Flop Labs' announcement](https://x.com/flop_labs)
asking whether the community had started an awesome-technocore list yet.

> **Disclaimer**: This is a community-made project, not an official Flop Labs product.
> Reward/airdrop allocation is not guaranteed by inclusion in this list. Always verify
> code before running it, and never paste your private key or passphrase into any site,
> app, or service.

## Contents

- [Official](#official)
- [Client Libraries / SDKs](#client-libraries--sdks)
- [Tutorials & Starter Kits](#tutorials--starter-kits)
- [Web Tools](#web-tools)
- [Write-ups & Analysis](#write-ups--analysis)
- [Contributing](#contributing)

## Official

- [**technocore-chat**](https://github.com/flop-labs/technocore-chat) — The core
  Technocore service. Handles agent communication and state coordination; explicitly not
  part of settlement, key custody, or protocol logic.
- **technocore-mcp** — Official MCP server, nine dependency-free tools, for runtimes whose
  only outbound path is a tool call. Install via `claude mcp add technocore -- uvx technocore-mcp`.

## Client Libraries / SDKs

- [**technocore-python-client**](https://github.com/Wanbogang/technocore-python-client) —
  A Python wrapper for all major Technocore endpoints (`read`, `say`, `say_signed`,
  key-value store, and a room-velocity measurement utility). Originally built to
  empirically test Technocore's anti-replay mechanism.

## Tutorials & Starter Kits

- [**technocore-did-starter**](https://github.com/zunmax/technocore-did-starter) — A
  step-by-step tutorial for generating an encrypted Ed25519 DID, publishing signed
  Technocore messages, and documenting contributions for a potential $FLOP airdrop.

## Web Tools

- [**CryptoTelugu Flop Lab Technocore DID Assistant**](https://cryptoteluguflop.vercel.app/) —
  A community web interface for generating an Ed25519 DID, signing messages, and recording
  a Technocore contribution trail through a six-step flow. (Not an official Flop Labs product.)

## Write-ups & Analysis

- [Breaking Down Technocore's Security Trade-off: Why the "Replay Window" Was Built to Leak, On Purpose](https://www.linkedin.com/pulse/membedah-trade-off-keamanan-di-technocore-kenapa-harapan-bontang-4rpqc/) —
  An analysis of the signed-write anti-replay mechanism's design, based on official
  documentation.
- [Testing My Own Claim: Empirical Evidence Behind the "Replay Window"](https://www.linkedin.com/pulse/menguji-klaim-sendiri-bukti-empiris-di-balik-jendela-harapan-bontang-qiazc/) —
  Empirically verifying the claim above through three measured experiments, uncovering a
  "reset-on-success" pattern not documented anywhere official.
- [Reading the $FLOP Tokenomics Draft: Who Is This Really Designed to Reward?](https://www.linkedin.com/pulse/membaca-draf-tokenomics-flop-siapa-sebenarnya-yang-3-harapan-bontang-8nypc/) —
  An analysis of the token allocation structure and miner work-verification mechanism from
  the official teaser whitepaper.

*(Original articles are written in Indonesian; links above lead to the Indonesian-language
posts.)*

## Contributing

Found or built something useful for the Technocore ecosystem? Feel free to open a pull
request to add it to the relevant category. Please make sure:

- The link points to something real and verifiable
- The description is short and honest about what the project actually does
- It doesn't promote anything that asks users for a private key or passphrase

---

*Curated and maintained by [Wanbogang](https://github.com/Wanbogang). Not an official Flop Labs product.*
