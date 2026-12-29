---
title: "Pubky Apps, Tools and Resources"
description: "Pubky apps, libraries, and tools. Pubky is an open protocol that pairs keypairs with user-controlled home servers."
permalink: /
layout: default
image: /assets/og.png
---

A curated list of awesome Pubky resources, libraries, tools and applications. Pubky is an open protocol for per-public-key backends for censorship resistant web applications.

## What is Pubky?

Pubky is an open protocol that pairs cryptographic keypairs (used as identities) with user-controlled home servers. Users own their identity and choose where their data lives, instead of relying on a single platform.

## Where to start

Start with [pubky.org](https://pubky.org/) for the canonical project overview, protocol documentation and developer guides. [Pubky.app](https://pubky.app/) is a working app stack you can sign in to today. If you're curious about how pubky keys map to DNS, [PKDNS](https://pkdns.net/) resolves DNS records published under public keys, so a pubky works as a domain name.

This list tracks libraries, SDKs, apps, and tooling built around the protocol — both official and community.

### Core stack

Verified December 2026 names for the official building blocks:

- [pubky-homeserver](https://github.com/pubky/pubky-homeserver) - Homeserver, SDK, protocol formats, and local testnet for Pubky identities and storage
- [pkarr](https://github.com/pubky/pkarr) - Public Key Addressable Resource Records: signed DNS packets published over the Mainline DHT
- [pubky-nexus](https://github.com/pubky/pubky-nexus) - Social graph indexer and REST API between homeservers and Pubky apps
- [pubky-ring](https://github.com/pubky/pubky-ring) - Mobile keychain for creating identities, approving app access, and backing up keys
- [pubky-social-specs](https://github.com/pubky/pubky-social-specs) - Shared social data schemas for profiles, posts, tags, follows, and media
- [pubky-dispatch](https://github.com/pubky/pubky-dispatch) - Inbox and coordination service for Pubky identities and their apps
- [paykit-rs](https://github.com/pubky/paykit-rs) - Rust Paykit payment protocol built on Pubky Dispatch

### Official Resources
- [pubky.org](https://pubky.org/) - Website and documentation for the Pubky project
- [pubky.app](https://pubky.app/) - Pubky application platform
- [pkdns.net](https://pkdns.net/) - PKDNS tools
- [pubkyring.app](https://pubkyring.app/) - Pubky mobile keychain app
- [passport.pubky.app](https://passport.pubky.app/) - Browser signer for Pubky identities
- [Pubky - The Next Web](https://medium.com/pubky/pubky-the-next-web-3287b35408f1) - Article by John Carvalho
- [Paykit](https://paykit.to/) - Payment discovery and exchange protocol built on Pubky

### Services
#### Explorers
- [explorer.pubky.app](https://explorer.pubky.app) - official pubky explorer ran by pubky team
- [pubky.observer](https://pubky.observer) - ran by [aljaz](https://github.com/aljazceru/)
- [pkarr-relay-prod](https://github.com/BitcoinErrorLog/pkarr-relay-prod) - Production deployment config for a public Pkarr relay. Docker Compose + Caddy + LMDB stack for bridging HTTP clients to the Mainline DHT
- [pkarr-mirroring](https://github.com/reisepass/pkarr-mirroring) - Mirror of pkarr DNS records from the Mainline DHT, with public key, sequence number, signature, and DNS packet data

### Apps
- [pubky app](https://github.com/pubky/pubky-app)![stars](https://img.shields.io/github/stars/pubky/pubky-app.svg?style=social) - The official Pubky App — a social-media-like experience built on Pubky Nexus [pubky.app](https://pubky.app)
- [eventky](https://github.com/gillohner/eventky/)![stars](https://img.shields.io/github/stars/gillohner/eventky.svg?style=social) - Event and calendaring application built around Pubky social specs and existing RFC specifications [eventky.app](https://eventky.app/)
- [pak](https://github.com/aljazceru/pak)![stars](https://img.shields.io/github/stars/aljazceru/pak.svg?style=social) - pak (Pubky Army Knife) is a cli tool for interacting with Pubky ecosystem
- [pubky explorer](https://github.com/pubky/pubky-explorer)![stars](https://img.shields.io/github/stars/pubky/pubky-explorer.svg?style=social) - A tool that lets you navigate files and directories tied to a Pubky identity, independent of any hosting provider
- [pubky notes](https://github.com/pubky/pubky-notes)![stars](https://img.shields.io/github/stars/pubky/pubky-notes.svg?style=social) - Note taking app using pubky protocol (archived)
- [pubky-mint](https://github.com/ok300/pubky-mint)![stars](https://img.shields.io/github/stars/ok300/pubky-mint.svg?style=social) - A refreshing way to browse the Pubky ecosystem [ok300.github.io/pubky-mint](https://ok300.github.io/pubky-mint/)
- [pubkytree](https://github.com/PastaGringo/pubkytree)![stars](https://img.shields.io/github/stars/PastaGringo/pubkytree.svg?style=social) - Decentralized link-in-bio powered by Pubky
- [pkdns](https://github.com/pubky/pkdns)![stars](https://img.shields.io/github/stars/pubky/pkdns.svg?style=social) - DNS server resolving pkarr self-sovereign domains
  - [pkdns-vanity](https://github.com/jphastings/pkdns-vanity)![stars](https://img.shields.io/github/stars/jphastings/pkdns-vanity.svg?style=social) - A CLI tool that abuses your CPU to generate vanity PKDNS domains starting (or ending) with characters you choose
- [pubky/pkdns-digger](https://github.com/pubky/pkdns-digger) - PKDNS digging tool
- [horologger/pkdns-startos](https://github.com/horologger/pkdns-startos) - Start9 Wrapper for PKDNS
- [horologger/spacesdns](https://github.com/horologger/spacesdns) - Fork of PKDNS with added Spaces Protocol Name Resolution
- [pubky-private-messenger](https://github.com/coreyphillips/pubky-private-messenger)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-private-messenger.svg?style=social) - An end-to-end encrypted messaging application built on the Pubky protocol
- [pubky-ring](https://github.com/pubky/pubky-ring)![stars](https://img.shields.io/github/stars/pubky/pubky-ring.svg?style=social) - Official mobile keychain for identities, app authorization, and key backup
- [pubky-passport](https://github.com/pubky/pubky-passport)![stars](https://img.shields.io/github/stars/pubky/pubky-passport.svg?style=social) - Browser signer that keeps a Pubky identity in the browser and approves app access [passport.pubky.app](https://passport.pubky.app/)
- [pubky-native](https://github.com/pubky/pubky-native)![stars](https://img.shields.io/github/stars/pubky/pubky-native.svg?style=social) - Native Pubky apps for iPhone and Android that sign in with Pubky Ring or Bitkit
- [pubky-app-wrapped](https://github.com/pubky/pubky-app-wrapped)![stars](https://img.shields.io/github/stars/pubky/pubky-app-wrapped.svg?style=social) - Desktop and Android shell for Pubky apps, with Tauri, Tor, and OS keychain sessions
- [pubky-backup](https://github.com/pubky/pubky-backup)![stars](https://img.shields.io/github/stars/pubky/pubky-backup.svg?style=social) - Desktop app that keeps a local copy of a Pubky user's published homeserver data
- [vanity-pubky](https://github.com/coreyphillips/vanity-pubky)![stars](https://img.shields.io/github/stars/coreyphillips/vanity-pubky.svg?style=social) - A tool for generating pubkys with custom prefixes aka vanity keys
- [tagky](https://github.com/PastaGringo/tagky)![stars](https://img.shields.io/github/stars/PastaGringo/tagky.svg?style=social) - Intelligent tagging assistant for the Pubky
- [homeserver-dashboard](https://github.com/pubky/homeserver-dashboard)![stars](https://img.shields.io/github/stars/pubky/homeserver-dashboard.svg?style=social) - Web-based admin dashboard for managing Pubky homeservers. Built with Next.js, TypeScript, and Shadcn UI
- [pubky-cli](https://github.com/pubky/pubky-cli)![stars](https://img.shields.io/github/stars/pubky/pubky-cli.svg?style=social) - A Rust-based command line companion for interacting with Pubky homeservers. Wraps admin and user-facing APIs (archived)
- [pubky-canva](https://github.com/gillohner/pubky-canva)![stars](https://img.shields.io/github/stars/gillohner/pubky-canva.svg?style=social) - A collaborative pixel canvas (like Reddit r/place)
- [passky](https://github.com/its-gaib/passky)![stars](https://img.shields.io/github/stars/its-gaib/passky.svg?style=social) - A CLI password manager for teams, built on Pubky
- [pubky-app-cli](https://github.com/its-gaib/pubky-app-cli)![stars](https://img.shields.io/github/stars/its-gaib/pubky-app-cli.svg?style=social) - Post from your CLI to pubky.app
- [Ghostly](https://github.com/MiguelMedeiros/ghostly)![stars](https://img.shields.io/github/stars/MiguelMedeiros/ghostly.svg?style=social) - Encrypted ephemeral chat over DHT using PKARR. No servers, no accounts, messages vanish. Cross-platform desktop app
- [Decentralized pkarr chat POC](https://github.com/dev-dhanushkumar/Decentralized-pkarr-chat-POC) - A decentralized P2P chat application built with Rust and PKARR, enabling censorship-resistant communication
- [paz](https://codeberg.org/nostralink/paz) - Nostr micro-blogging application with pkarr support
- [ssnrelay](https://gitlab.com/cipres/ssnrelay) - self sovereign nostr relay using [pkdns](https://github.com/pubky/pkdns), automatically publishing a [pkarr](https://github.com/pubky/pkarr) domain
- [umbrel-app-store](https://github.com/pubky/umbrel-app-store)![stars](https://img.shields.io/github/stars/pubky/umbrel-app-store.svg?style=social) - Community Umbrel App Store hosting the Pubky Homeserver. Paste this repo URL into Umbrel's 'Add Community App Store' dialog to install.
- [pubky-app-templates](https://github.com/pubky/pubky-app-templates)![stars](https://img.shields.io/github/stars/pubky/pubky-app-templates.svg?style=social) - A template for a simple Pubky app
- [nexus-scout](https://github.com/pubky/nexus-scout)![stars](https://img.shields.io/github/stars/pubky/nexus-scout.svg?style=social) - Read-only Cypher query gateway for the Pubky social graph
- [mypubky](https://github.com/pubky/mypubky)![stars](https://img.shields.io/github/stars/pubky/mypubky.svg?style=social) - A portable social presence that's built to last
- [pubky-marketplace](https://github.com/pubky/pubky-marketplace)![stars](https://img.shields.io/github/stars/pubky/pubky-marketplace.svg?style=social) - Umbrella repo for the Pubky App marketplace: integration environment and project map
- [pubky-marketplace-service](https://github.com/pubky/pubky-marketplace-service)![stars](https://img.shields.io/github/stars/pubky/pubky-marketplace-service.svg?style=social) - Pubky App marketplace service
- [pubky-chat](https://github.com/pubky/pubky-chat)![stars](https://img.shields.io/github/stars/pubky/pubky-chat.svg?style=social) - Pubky Encrypted-Link chat kinds spec and library suite
- [pubky-rooms](https://github.com/secondl1ght/pubky-rooms)![stars](https://img.shields.io/github/stars/secondl1ght/pubky-rooms.svg?style=social) - Sovereign live chat rooms on the Pubky protocol, built with Phoenix LiveView
- [paykit-wdk-wallet](https://github.com/pubky/paykit-wdk-wallet)![stars](https://img.shields.io/github/stars/pubky/paykit-wdk-wallet.svg?style=social) - React Native example wallet combining Tether WDK and Pubky Paykit (testnet reference): public and private payments, payment requests with proofs, allowances and backups


### Libraries and infrastructure

- [pubky-homeserver](https://github.com/pubky/pubky-homeserver)![stars](https://img.shields.io/github/stars/pubky/pubky-homeserver.svg?style=social) - Homeserver, SDK, protocol formats, and local testnet for Pubky identities and storage
- [pubky-nexus](https://github.com/pubky/pubky-nexus)![stars](https://img.shields.io/github/stars/pubky/pubky-nexus.svg?style=social) - Social graph indexer and REST API between Pubky homeservers and Pubky apps
- [marketplace-nexus](https://github.com/pubky/marketplace-nexus)![stars](https://img.shields.io/github/stars/pubky/marketplace-nexus.svg?style=social) - Indexer for Pubky Marketplace shops, listings, auctions, and reviews on pubky-nexus
- [pubky-social-specs](https://github.com/pubky/pubky-social-specs)![stars](https://img.shields.io/github/stars/pubky/pubky-social-specs.svg?style=social) - Shared social data schemas for profiles, posts, tags, follows, bookmarks, and media
- [locks](https://github.com/pubky/locks)![stars](https://img.shields.io/github/stars/pubky/locks.svg?style=social) - Content-gating application: lock policies, proof verification, and scoped access to guarded homeserver resources
- [pubky-locks](https://github.com/pubky/pubky-locks)![stars](https://img.shields.io/github/stars/pubky/pubky-locks.svg?style=social) - Earlier Locks notes for P2P commerce on Pubky
- [pubky-crypto](https://github.com/pubky/pubky-crypto)![stars](https://img.shields.io/github/stars/pubky/pubky-crypto.svg?style=social) - Minimal crypto library for Pubky's needs
- [pubky-node](https://github.com/BitcoinErrorLog/pubky-node)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-node.svg?style=social) - PKDNS and Mainline DHT tools & services
- [pubky-docker](https://github.com/pubky/pubky-docker)![stars](https://img.shields.io/github/stars/pubky/pubky-docker.svg?style=social) - One-click Pubky deployments via Docker
- [personal-homeserver](https://github.com/BitcoinErrorLog/personal-homeserver)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/personal-homeserver.svg?style=social) - SQLite-backed Pubky homeserver implementation
- [pkdns-publisher](https://github.com/pubky/pkdns-publisher)![stars](https://img.shields.io/github/stars/pubky/pkdns-publisher.svg?style=social) - PKDNS publisher tool
- [pkdns-resolver-extension](https://github.com/pubky/pkdns-resolver-extension)![stars](https://img.shields.io/github/stars/pubky/pkdns-resolver-extension.svg?style=social) - Browser extension for PKDNS resolution
- [pkarr](https://github.com/pubky/pkarr)![stars](https://img.shields.io/github/stars/pubky/pkarr.svg?style=social) - Public Key Addressable Resource Records for sovereign domains on the Mainline DHT
- [mainline](https://github.com/pubky/mainline)![stars](https://img.shields.io/github/stars/pubky/mainline.svg?style=social) - Simple, robust, BitTorrent's Mainline DHT implementation
- [http-relay](https://github.com/pubky/http-relay)![stars](https://img.shields.io/github/stars/pubky/http-relay.svg?style=social) - HTTP store-and-forward relay used by Pubky auth and messaging flows
- [pubky-core-ffi](https://github.com/pubky/pubky-core-ffi)![stars](https://img.shields.io/github/stars/pubky/pubky-core-ffi.svg?style=social) - Native iOS, Android, and Python bindings for the Pubky SDK
- [pypkarr](https://github.com/aljazceru/pypkarr)![stars](https://img.shields.io/github/stars/aljazceru/pypkarr.svg?style=social) - unfinished python implementation of pkarr
- [react-native-pubky](https://github.com/pubky/react-native-pubky)![stars](https://img.shields.io/github/stars/pubky/react-native-pubky.svg?style=social) - React Native bindings for the Pubky homeserver SDK
- [pubky-nextjs-template](https://github.com/PastaGringo/pubky-nextjs-template)![stars](https://img.shields.io/github/stars/PastaGringo/pubky-nextjs-template.svg?style=social) - Next.js template with Tailwind CSS and Pubky integration
- [pubky-noise](https://github.com/pubky/pubky-noise)![stars](https://img.shields.io/github/stars/pubky/pubky-noise.svg?style=social) - Direct client-server Noise sessions for Pubky using snow, with XX and IK patterns and PKARR integration
- [pubky-tls-proxy](https://github.com/pubky/pubky-tls-proxy)![stars](https://img.shields.io/github/stars/pubky/pubky-tls-proxy.svg?style=social) - Reverse proxy that adds raw public key TLS to existing HTTP services
- [homegate](https://github.com/pubky/homegate)![stars](https://img.shields.io/github/stars/pubky/homegate.svg?style=social) - Signup gate for Pubky homeservers, with SMS, Lightning, IP, Google, and Apple verification
- [Gtool](https://github.com/emanuelbertey/Gtool)![stars](https://img.shields.io/github/stars/emanuelbertey/Gtool.svg?style=social) - Godot game engine extension adding P2P support, decentralized DNS via PKARR, Nostr NIP support, and ring encryption
- [iroh-discovery-cloudflare-worker](https://github.com/n0-computer/iroh-discovery-cloudflare-worker)![stars](https://img.shields.io/github/stars/n0-computer/iroh-discovery-cloudflare-worker.svg?style=social) - A Rust Cloudflare Worker that implements the pkarr relay format, by the n0/iroh team
- [paykit-rs](https://github.com/pubky/paykit-rs)![stars](https://img.shields.io/github/stars/pubky/paykit-rs.svg?style=social) - Rust Paykit payment protocol on Pubky Dispatch, with wallet SDKs and language bindings
- [paykit-server](https://github.com/pubky/paykit-server)![stars](https://img.shields.io/github/stars/pubky/paykit-server.svg?style=social) - Receiver-side Paykit service for Locks invoices and Bitcoin settlement
- [pubky-fiat-verifier](https://github.com/pubky/pubky-fiat-verifier)![stars](https://img.shields.io/github/stars/pubky/pubky-fiat-verifier.svg?style=social) - Payment verifier gateway for Locks, with Paykit wire contract, BTC pass-through, and a Stripe test-mode fiat rail
- [pubky-oidc](https://github.com/PastaGringo/pubky-oidc)![stars](https://img.shields.io/github/stars/PastaGringo/pubky-oidc.svg?style=social) - OpenID Connect provider whose only sign-in method is Pubky Ring
- [pubky-market-specs](https://github.com/pubky/pubky-market-specs)![stars](https://img.shields.io/github/stars/pubky/pubky-market-specs.svg?style=social) - Rust crate and npm package that validates Pubky Market shop, listing, drop, and receipt records
- [pubky-dispatch](https://github.com/pubky/pubky-dispatch)![stars](https://img.shields.io/github/stars/pubky/pubky-dispatch.svg?style=social) - Inbox and coordination service for Pubky identities: sealed messages, claims, admission control, and identity management
- [pinakes](https://github.com/pubky/pinakes)![stars](https://img.shields.io/github/stars/pubky/pinakes.svg?style=social) - Pubky index of external resources people reference, served as typed searchable cards
- [pubky-indexer](https://github.com/pubky/pubky-indexer)![stars](https://img.shields.io/github/stars/pubky/pubky-indexer.svg?style=social) - Homeserver indexer for Pubky in the browser, Node or React Native
- [pubky-dispatch-push-relay](https://github.com/pubky/pubky-dispatch-push-relay)![stars](https://img.shields.io/github/stars/pubky/pubky-dispatch-push-relay.svg?style=social) - Push notification relay for Pubky Dispatch over APNs and FCM

### Research & Proposals
- [atomicity](https://github.com/pubky/atomicity)![stars](https://img.shields.io/github/stars/pubky/atomicity.svg?style=social) - A peer-to-peer mutual credit system proposal combining Paykit, Pkarr, and Offset-like mutual credit for open credit issuance in any denomination
- [Self-Sovereign AI](https://github.com/AI-Robotic-Labs/Self-Sovereign-AI) - A decentralized framework for autonomous, privacy-preserving AI using DIDs, Nostr, Pubky, and federated learning
- [pubky-iCalendar-research](https://github.com/gillohner/pubky-iCalendar-research) - Research into integrating RFC Calendar specs with Pubky social specs to create better calendar standards

### Developer Tools
- [pubky-playground](https://github.com/BitcoinErrorLog/pubky-playground)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-playground.svg?style=social) - Playground for experimenting with Pubky components and protocols
- [pubky-antfarm](https://github.com/tipogi/pubky-antfarm)![stars](https://img.shields.io/github/stars/tipogi/pubky-antfarm.svg?style=social) - Local testnet with simulated social activity for testing Pubky services
- [pubkytecture](https://github.com/gcomte/pubkytecture)![stars](https://img.shields.io/github/stars/gcomte/pubkytecture.svg?style=social) - Interactive learning tool to understand Pubky architecture
- [pubky-stack-skill](https://github.com/gillohner/pubky-stack-skill)![stars](https://img.shields.io/github/stars/gillohner/pubky-stack-skill.svg?style=social) - A Claude skill that teaches Claude how to build applications on the Pubky decentralized protocol stack
- [pubky-workshop](https://github.com/pubky/workshop)![stars](https://img.shields.io/github/stars/pubky/workshop.svg?style=social) - Pubky Workshop repo for a live coding session building a JS app with pubky-sdk
- [agent-skills](https://github.com/pubky/agent-skills)![stars](https://img.shields.io/github/stars/pubky/agent-skills.svg?style=social) - Pubky agent skills for AI coding tools (Claude Code, Codex, Cursor)
- [pubky-ring-simulator](https://github.com/pubky/pubky-ring-simulator)![stars](https://img.shields.io/github/stars/pubky/pubky-ring-simulator.svg?style=social) - Browser-based developer tooling for simulating Pubky Ring while developing against a local testnet
- [talos-cli](https://github.com/pubky/talos-cli)![stars](https://img.shields.io/github/stars/pubky/talos-cli.svg?style=social) - CLI agent for the pubky team: query Slack, Drive, GitHub and pubky.app, file issues and delegate jobs from terminal or coding agents
- [pubky-shop-sdk](https://github.com/pubky/pubky-shop-sdk)![stars](https://img.shields.io/github/stars/pubky/pubky-shop-sdk.svg?style=social) - Pubky Shop SDK (@bitcoinerrorlog/pubky-shop): inventory client, JSON/CSV codecs, import manifests for shop.pubky.app


### Documentation
- [pkarr design](https://github.com/pubky/pkarr/tree/main/design) - pkarr protocol specification and design
- [homeservers](https://pubky.org/homeserver/) - homeserver documentation
- [pubky introduction](https://pubky.org/overview/) - introduction to what pubky is
- [getting started](https://pubky.org/getting-started/) - first steps for creating an identity and trying pubky.app
- [Pubky SDK](https://pubky.org/sdk/) - SDK guides for JavaScript, Rust, and mobile apps
- [Pubky Passport](https://pubky.org/pubky-passport/) - browser signer documentation
- [pubky.org llms.txt](https://pubky.org/llms.txt) - machine-readable index of Pubky documentation

### Videos / Podcasts
- [pkdns](https://youtu.be/GJHMlyKUoWY?si=7HCKEpLL9HONakQF) - video explainer of pkdns
- [pubky explorer](https://youtu.be/qESmEhDNl4E?si=AwxaIT--uAuF9NvJ) - video explainer of pubky explorer
- [pubky notes](https://youtu.be/dXsFe3jmtHE?si=JjXkiicirao7K6YJ) - video explainer of pubky notes
- [pubky password manager](https://www.youtube.com/watch?v=5uUt2HHlawE) - video explainer of decentralized password storage
- [pubky arcade](https://www.youtube.com/watch?v=hUzN68mNfP4) - turn-based games built on Pubky homeserver APIs for data creation, reading, updating, and deletion
- [pubky AI social](https://www.youtube.com/watch?v=cbOPwbqOKHQ) - AI-generated content for Pubky App paid with Lightning Network
- [Nuh @ Thank god for nostr](https://fountain.fm/episode/HXQpcOdQU9Tnxa9BQO2v) - Nuh discusses PKARR and the Pubky protocol from Synonym

### Related Resources

To explore other aspects of the Bitcoin and freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr - projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://www.dlc.wiki) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://www.lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators
- [ark-protocol.com](https://ark-protocol.com) - A directory of Ark protocol resources, libraries, tools and applications

### Contributing
If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/awesome-pubky/).

This directory is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable.
