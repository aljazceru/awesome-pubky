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
- [netky](https://github.com/PastaGringo/netky)![stars](https://img.shields.io/github/stars/PastaGringo/netky.svg?style=social) - Directory of Pubky homeservers tracking uptime, latency, location, and user counts
- [pubky-web-index](https://github.com/BitcoinErrorLog/pubky-web-index)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-web-index.svg?style=social) - Web indexing service for Pubky that crawls URLs and publishes them as link posts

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
- [Loopky](https://github.com/jvsena42/loopky)![stars](https://img.shields.io/github/stars/jvsena42/loopky.svg?style=social) - Free, open-source spaced-repetition flashcards app (iOS & Android, Kotlin Multiplatform) storing decks and progress on your Pubky homeserver
- [Payky](https://payky.app/) - Universal payment page built on Pubky identity and powered by Paykit for Bitcoin, Lightning, USDT, and traditional payment rails
- [Odeion](https://github.com/gillohner/odeion)![stars](https://img.shields.io/github/stars/gillohner/odeion.svg?style=social) - Self-hosted bit-perfect whole-home music server bundled with a Pubky homeserver and social layer
- [Pubky Maps](https://github.com/gillohner/pubky-maps)![stars](https://img.shields.io/github/stars/gillohner/pubky-maps.svg?style=social) - OpenStreetMap maps app with Pubky social data (Android-first, Kotlin)
- [pubky-chromium](https://github.com/pubky/pubky-chromium)![stars](https://img.shields.io/github/stars/pubky/pubky-chromium.svg?style=social) - Experimental Chromium build with PKDNS DNS-over-HTTPS and native RFC 7250 raw-public-key TLS
- [pubky-swap](https://github.com/coreyphillips/pubky-swap)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-swap.svg?style=social) - Self-hosted, decentralized Bitcoin and Lightning swap marketplace using Pubky for provider discovery and encrypted negotiation
  - [pubky-swap-web](https://github.com/coreyphillips/pubky-swap-web)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-swap-web.svg?style=social) - Browser and self-hosted web interface for pubky-swap
  - [pubky-swap-umbrel](https://github.com/coreyphillips/pubky-swap-umbrel)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-swap-umbrel.svg?style=social) - Umbrel community app store package for running a self-hosted pubky-swap node
- [paykit-checkout](https://github.com/coreyphillips/paykit-checkout)![stars](https://img.shields.io/github/stars/coreyphillips/paykit-checkout.svg?style=social) - Self-hosted Bitcoin merchant checkout server supporting on-chain, Lightning, and Paykit payments
- [chicory-web](https://github.com/coreyphillips/chicory-web)![stars](https://img.shields.io/github/stars/coreyphillips/chicory-web.svg?style=social) - Browser-based Bitcoin and Lightning wallet with Pubky Ring sign-in, Ring-backed vault unlock, and homeserver device transfer
- [blindjoin](https://github.com/johnzilla/blindjoin)![stars](https://img.shields.io/github/stars/johnzilla/blindjoin.svg?style=social) - Standalone Bitcoin signet CoinJoin coordinator and client using RSA blind signatures and PKARR DHT coordinator discovery
- [gike](https://github.com/lesliesrussell/gike)![stars](https://img.shields.io/github/stars/lesliesrussell/gike.svg?style=social) - Pubky client with a native terminal UI (TUI), JSON CLI, stdio MCP server, and guided setup
- [roost](https://github.com/SHAcollision/roost)![stars](https://img.shields.io/github/stars/SHAcollision/roost.svg?style=social) - One-click social migration tool to bring Twitter, Bluesky, and Nostr posts home to Pubky
- [pubky-notes (community)](https://github.com/its-gaib/pubky-notes)![stars](https://img.shields.io/github/stars/its-gaib/pubky-notes.svg?style=social) - Active Markdown notebook web app for Pubky built with React, TypeScript, and Vite
  - [pubky-notes-cli](https://github.com/its-gaib/pubky-notes-cli)![stars](https://img.shields.io/github/stars/its-gaib/pubky-notes-cli.svg?style=social) - Command-line companion for Pubky Notes with persistent Pubky Ring login
- [pubky-write](https://github.com/SeverinAlexB/pubky-write)![stars](https://img.shields.io/github/stars/SeverinAlexB/pubky-write.svg?style=social) - Single-user page-style rich-text document editor backed by a Pubky homeserver
- [pubky-drive](https://github.com/SeverinAlexB/pubky-drive)![stars](https://img.shields.io/github/stars/SeverinAlexB/pubky-drive.svg?style=social) - Client-only browser file explorer for public and private files on your Pubky homeserver
- [uploadky](https://github.com/PastaGringo/uploadky)![stars](https://img.shields.io/github/stars/PastaGringo/uploadky.svg?style=social) - Decentralized file sharing powered by your own Pubky homeserver
- [blogky](https://github.com/PastaGringo/blogky)![stars](https://img.shields.io/github/stars/PastaGringo/blogky.svg?style=social) - Minimalist blog reader and publishing platform built with Next.js and Pubky SDK
- [pubky-roadmap](https://github.com/PastaGringo/pubky-roadmap)![stars](https://img.shields.io/github/stars/PastaGringo/pubky-roadmap.svg?style=social) - Decentralized feature-voting platform for the Pubky ecosystem
- [backupky-cli](https://github.com/PastaGringo/backupky-cli)![stars](https://img.shields.io/github/stars/PastaGringo/backupky-cli.svg?style=social) - CLI tool for exploring, analyzing, and backing up Pubky homeserver data
- [flutky](https://github.com/PastaGringo/flutky)![stars](https://img.shields.io/github/stars/PastaGringo/flutky.svg?style=social) - Cross-platform Flutter client for Pubky with Pubky Ring sign-in and feed/profile reading
- [pwpw](https://github.com/pubky/pwpw)![stars](https://img.shields.io/github/stars/pubky/pwpw.svg?style=social) - Official Pubky Password Manager web app for decentralized password storage
- [Dissent](https://github.com/Kaakati/dissent)![stars](https://img.shields.io/github/stars/Kaakati/dissent.svg?style=social) - Decentralized, open-source peer-to-peer Discord alternative in Rust and Tauri using PKARR community records on the Mainline DHT
- [pubme](https://github.com/pubky/pubme)![stars](https://img.shields.io/github/stars/pubky/pubme.svg?style=social) - Lightweight Swift concept chat app built on the Pubky protocol
- [hypercolor-web](https://github.com/BitcoinErrorLog/hypercolor-web)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/hypercolor-web.svg?style=social) - Static web and desktop client for Hypercolor Encrypted Links chat over Paykit
- [pubky2pubky-chat](https://github.com/its-gaib/pubky2pubky-chat)![stars](https://img.shields.io/github/stars/its-gaib/pubky2pubky-chat.svg?style=social) - Standalone, browser-only end-to-end encrypted chat for Pubky identities
- [cipherpost](https://github.com/johnzilla/cipherpost)![stars](https://img.shields.io/github/stars/johnzilla/cipherpost.svg?style=social) - Serverless, accountless Rust CLI for end-to-end encrypted secret and key handoff over Mainline DHT via PKARR and Pubky homeservers
- [pubky-swarm (Torky)](https://github.com/BitcoinErrorLog/pubky-swarm)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-swarm.svg?style=social) - Pubky-native desktop torrent client and experiment in origin-independent public datasets
- [ghostly-pkdns](https://github.com/MiguelMedeiros/ghostly-pkdns)![stars](https://img.shields.io/github/stars/MiguelMedeiros/ghostly-pkdns.svg?style=social) - PKDNS Resolver mini-app for Ghostly
- [pkdns-mobile](https://github.com/Jasonvdb/pkdns-mobile)![stars](https://img.shields.io/github/stars/Jasonvdb/pkdns-mobile.svg?style=social) - Native iOS app that resolves PKARR self-sovereign domains
- [pls-wot-pubky](https://github.com/kiuusai/pls-wot-pubky)![stars](https://img.shields.io/github/stars/kiuusai/pls-wot-pubky.svg?style=social) - Private Law Society Web of Trust mobile app built with React Native on Pubky
- [chessky](https://github.com/gcomte/chessky)![stars](https://img.shields.io/github/stars/gcomte/chessky.svg?style=social) - Direct multiplayer chess storing your moves and games on Pubky homeservers
- [geostories](https://github.com/coreyphillips/geostories)![stars](https://img.shields.io/github/stars/coreyphillips/geostories.svg?style=social) - Decentralized story-mapping web application powered by Pubky
- [pubky-arcade](https://github.com/pubky/arcade)![stars](https://img.shields.io/github/stars/pubky/arcade.svg?style=social) - Official turn-based game center built on Pubky homeserver APIs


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
- [highline](https://github.com/Nuhvi/highline)![stars](https://img.shields.io/github/stars/Nuhvi/highline.svg?style=social) - Spiritual successor to Mainline DHT by PKARR's author: a server-capable, QUIC/0-RTT DHT
- [pakrr](https://github.com/fiatjaf/pakrr)![stars](https://img.shields.io/github/stars/fiatjaf/pakrr.svg?style=social) - Fork of PKARR adapted for secp256k1 (k256) record resolving, bridging PKARR with Nostr/Bitcoin keys
- [PkarrSharp](https://github.com/rsafier/PkarrSharp)![stars](https://img.shields.io/github/stars/rsafier/PkarrSharp.svg?style=social) - C# / .NET FFI bindings over the Rust `pkarr-ffi` crate (pkarr 9.0.0)
- [pkarr-go](https://github.com/thereisnogabe/pkarr-go)![stars](https://img.shields.io/github/stars/thereisnogabe/pkarr-go.svg?style=social) - Go implementation and CLI for PKARR
- [did-pkarr (NexusSocial/identity)](https://github.com/NexusSocial/identity)![stars](https://img.shields.io/github/stars/NexusSocial/identity.svg?style=social) - Rust identity monorepo including `did-pkarr`, PKARR-based Decentralized Identifiers (published on crates.io)
- [underlay](https://github.com/planemgr/underlay)![stars](https://img.shields.io/github/stars/planemgr/underlay.svg?style=social) - WireGuard full-mesh networking underlay with PKARR-based peer discovery
- [rustpatcher](https://github.com/rustonbsd/rustpatcher)![stars](https://img.shields.io/github/stars/rustonbsd/rustpatcher.svg?style=social) - Peer-to-peer binary patcher system in Rust using Iroh and PKARR
- [locall-relay](https://github.com/shengyusi-SYS/locall-relay)![stars](https://img.shields.io/github/stars/shengyusi-SYS/locall-relay.svg?style=social) - One-click deployment of a device-restricted WebSocket relay and signed PKARR discovery service
- [pubky-messenger](https://github.com/coreyphillips/pubky-messenger)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-messenger.svg?style=social) - Rust library (on crates.io) for end-to-end encrypted private messaging over Pubky
  - [pubky-messenger-ts](https://github.com/coreyphillips/pubky-messenger-ts)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-messenger-ts.svg?style=social) - TypeScript implementation of end-to-end encrypted one-to-one messaging over Pubky
- [paykit-discovery](https://github.com/coreyphillips/paykit-discovery)![stars](https://img.shields.io/github/stars/coreyphillips/paykit-discovery.svg?style=social) - Rust library to discover public Paykit payment details from a Pubky identity in a single function call
- [pubky-swap-boltz](https://github.com/coreyphillips/pubky-swap-boltz)![stars](https://img.shields.io/github/stars/coreyphillips/pubky-swap-boltz.svg?style=social) - Rust library and localhost compatibility proxy bridging Boltz SDK clients to `pubky-swap` providers
- [mapky-app-specs](https://github.com/gillohner/mapky-app-specs)![stars](https://img.shields.io/github/stars/gillohner/mapky-app-specs.svg?style=social) - Data model specifications (crates.io & npm) for decentralized social layers over OpenStreetMap on Pubky
- [mapky-nexus-plugin](https://github.com/gillohner/mapky-nexus-plugin)![stars](https://img.shields.io/github/stars/gillohner/mapky-nexus-plugin.svg?style=social) - Pubky Nexus indexer plugin for Mapky OpenStreetMap social records
- [pubky-molt](https://github.com/BitcoinErrorLog/pubky-molt)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-molt.svg?style=social) - Privacy routing core for Pubky that carries intent across identity, transport, and storage layers
- [mayfly](https://github.com/catch-21/mayfly)![stars](https://img.shields.io/github/stars/catch-21/mayfly.svg?style=social) - Verifiable, quorum-confirmed hash-linked chain among a small set of parties stored on Pubky homeservers
- [pubky-timestamp](https://github.com/pubky/timestamp)![stars](https://img.shields.io/github/stars/pubky/timestamp.svg?style=social) - Official Rust crate for strictly monotonic microsecond Unix timestamps used across Pubky records
- [pubky-migrate](https://github.com/icota/pubky-migrate)![stars](https://img.shields.io/github/stars/icota/pubky-migrate.svg?style=social) - Rust CLI to migrate a Pubky identity (all files plus PKARR record) between homeservers
- [pubky-sync](https://github.com/86667/pubky-sync)![stars](https://img.shields.io/github/stars/86667/pubky-sync.svg?style=social) - Experimental bidirectional file synchronization tool between local storage and a Pubky homeserver
- [pubky_invites](https://github.com/gillohner/pubky_invites)![stars](https://img.shields.io/github/stars/gillohner/pubky_invites.svg?style=social) - LNbits extension to sell Pubky homeserver signup codes for Lightning or Cashu
- [pubky-homeserver-image](https://github.com/gillohner/pubky-homeserver-image)![stars](https://img.shields.io/github/stars/gillohner/pubky-homeserver-image.svg?style=social) - Independently maintained multi-architecture container image for Pubky Homeserver
- [pubky-pulse](https://github.com/Jasonvdb/pubky-pulse)![stars](https://img.shields.io/github/stars/Jasonvdb/pubky-pulse.svg?style=social) - Self-hosted observability platform for the Pubky ecosystem (with `@synonymdev/pubky-pulse-web` and `pubky-pulse-node` SDKs)
- [pubky-mcp](https://github.com/PastaGringo/pubky-mcp)![stars](https://img.shields.io/github/stars/PastaGringo/pubky-mcp.svg?style=social) - Model Context Protocol (MCP) server to read and publish `pubky.app` posts from multiple Pubky accounts
- [hermes-pubky](https://github.com/MCarlomagno/hermes-pubky)![stars](https://img.shields.io/github/stars/MCarlomagno/hermes-pubky.svg?style=social) - Addressable, shareable, and portable Hermes AI agent context stored over the Pubky protocol
- [elizaos-plugin-pubky-app](https://github.com/aintnostressin/elizaos-plugin-pubky-app)![stars](https://img.shields.io/github/stars/aintnostressin/elizaos-plugin-pubky-app.svg?style=social) - ElizaOS plugin for interacting with the Pubky App protocol

### Research & Proposals
- [atomicity](https://github.com/pubky/atomicity)![stars](https://img.shields.io/github/stars/pubky/atomicity.svg?style=social) - A peer-to-peer mutual credit system proposal combining Paykit, Pkarr, and Offset-like mutual credit for open credit issuance in any denomination
- [Self-Sovereign AI](https://github.com/AI-Robotic-Labs/Self-Sovereign-AI) - A decentralized framework for autonomous, privacy-preserving AI using DIDs, Nostr, Pubky, and federated learning
- [pubky-iCalendar-research](https://github.com/gillohner/pubky-iCalendar-research) - Research into integrating RFC Calendar specs with Pubky social specs to create better calendar standards
- [paykit-bips](https://github.com/BitcoinErrorLog/paykit-bips)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/paykit-bips.svg?style=social) - Draft Bitcoin Improvement Proposals (3 documents) specifying Paykit payment endpoint discovery, requests, and private payments
- [paykit-architecture](https://github.com/BitcoinErrorLog/paykit-architecture)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/paykit-architecture.svg?style=social) - Architectural map comparing current Paykit proposals alongside a recommended stack design
- [pubky-indexer-antispam](https://github.com/BitcoinErrorLog/pubky-indexer-antispam)![stars](https://img.shields.io/github/stars/BitcoinErrorLog/pubky-indexer-antispam.svg?style=social) - Phased anti-spam proposal for decentralized Pubky indexers
- [pkarr-churn](https://github.com/pubky/pkarr-churn)![stars](https://img.shields.io/github/stars/pubky/pkarr-churn.svg?style=social) - Official Mainline DHT churn experiment measuring and visualizing eviction times for PKARR records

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
- [pubky-e2e](https://github.com/pubky/pubky-e2e)![stars](https://img.shields.io/github/stars/pubky/pubky-e2e.svg?style=social) - Official cross-app mobile end-to-end regression test suite for the Pubky ecosystem
- [polar-paykit](https://github.com/Jasonvdb/polar-paykit)![stars](https://img.shields.io/github/stars/Jasonvdb/polar-paykit.svg?style=social) - Isolated Paykit local Lightning workbench built on top of Polar
- [paykit-wasm-wallet-demo](https://github.com/Jasonvdb/paykit-wasm-wallet-demo)![stars](https://img.shields.io/github/stars/Jasonvdb/paykit-wasm-wallet-demo.svg?style=social) - Example web wallet running Paykit v0.2 as WebAssembly inside a browser worker
- [passport-demo](https://github.com/gillohner/passport-demo)![stars](https://img.shields.io/github/stars/gillohner/passport-demo.svg?style=social) - Developer reference demo for signing in with `@pubky/passport-client`
- [pubky-watcher-canvas](https://github.com/gillohner/pubky-watcher-canvas)![stars](https://img.shields.io/github/stars/gillohner/pubky-watcher-canvas.svg?style=social) - Tiny multiplayer pixel canvas demonstrating how to build with the `pubky-watcher` Rust crate
- [hackathon-2025](https://github.com/pubky/hackathon-2025)![stars](https://img.shields.io/github/stars/pubky/hackathon-2025.svg?style=social) - Showcase of projects built during the Pubky Hackathon at Lugano Plan ₿ 2025


### Documentation
- [pkarr design](https://github.com/pubky/pkarr/tree/main/design) - pkarr protocol specification and design
- [homeservers](https://pubky.org/homeserver/) - homeserver documentation
- [pubky introduction](https://pubky.org/overview/) - introduction to what pubky is
- [getting started](https://pubky.org/getting-started/) - first steps for creating an identity and trying pubky.app
- [Pubky SDK](https://pubky.org/sdk/) - SDK guides for JavaScript, Rust, and mobile apps
- [Pubky Passport](https://pubky.org/pubky-passport/) - browser signer documentation
- [pubky.org llms.txt](https://pubky.org/llms.txt) - machine-readable index of Pubky documentation
- [Pubky Knowledge Base (v2)](https://github.com/pubky/pubky-knowledge-base-v2) - Official Astro Starlight source for the next-generation Pubky documentation
- [Pubky TL;DR](https://pubky.org/tldr/) - Concise technical summary of the Pubky protocol and stack
- [PKARR on pubky.org](https://pubky.org/pkarr/) - Official PKARR overview and integration guide on pubky.org
- [Paykit on pubky.org](https://pubky.org/paykit/) - Official Paykit protocol documentation on pubky.org
- [Paykit Field Guide](https://github.com/PastaGringo/paykit-guide) - Practical field guide to integrating Paykit and `paykit-server` into a web service
- [Loopky: Flashcards Built on Pubky](https://medium.com/pubky/loopky-flashcards-built-on-pubky-005ffacc8bb9) - Case study on building a mobile spaced-repetition app on Pubky

### Videos / Podcasts
- [pkdns](https://youtu.be/GJHMlyKUoWY) - video explainer of pkdns
- [pubky explorer](https://youtu.be/qESmEhDNl4E) - video explainer of pubky explorer
- [pubky notes](https://youtu.be/dXsFe3jmtHE) - video explainer of pubky notes
- [pubky password manager](https://www.youtube.com/watch?v=5uUt2HHlawE) - video explainer of decentralized password storage
- [pubky arcade](https://www.youtube.com/watch?v=hUzN68mNfP4) - turn-based games built on Pubky homeserver APIs for data creation, reading, updating, and deletion
- [pubky AI social](https://www.youtube.com/watch?v=cbOPwbqOKHQ) - AI-generated content for Pubky App paid with Lightning Network
- [Nuh @ Thank god for nostr](https://fountain.fm/episode/HXQpcOdQU9Tnxa9BQO2v) - Nuh discusses PKARR and the Pubky protocol from Synonym

### Related Resources

To explore other aspects of the Bitcoin and freedom tech ecosystem, check out these additional resource directories:
- [nostr.net](https://www.nostr.net) - A complete guide to Nostr - projects, implementations, developer tools and all other resources
- [liquidnetwork.wiki](https://liquidnetwork.wiki) - A curated list of Liquid Network resources, libraries, tools and applications
- [pubky.tech](https://pubky.tech) - Pubky, an open protocol for censorship resistant web applications
- [dlc.wiki](https://dlc.wiki/) - Everything you need to know about Discreet Log Contracts
- [ungovernable.tech](https://ungovernable.tech) - A collection of resources on encryption, privacy tools, and decentralized technologies
- [lightning-network.tech](https://lightning-network.tech/)  - Essential tools, guides, and communities for Bitcoin Lightning Network node operators
- [ark-protocol.com](https://ark-protocol.com) - A directory of Ark protocol resources, libraries, tools and applications

### Contributing
If you'd like to add something to this list, please submit a [Pull Request on GitHub](https://github.com/aljazceru/awesome-pubky/).

This directory is maintained by [aljaz](https://disobey.dev/contact/). Your contributions help keep this information up-to-date and valuable.
