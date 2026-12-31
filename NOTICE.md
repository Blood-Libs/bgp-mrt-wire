# NOTICE

`bgp_mrt_wire` (`Blood-Libs/bgp-mrt-wire`) is an independent, clean-room pure Blood
implementation of BGP-4 wire message codecs and MRT Routing Information Export Format
(`TABLE_DUMP_V2`, `BGP4MP`, `BGP4MP_ET`) parsers and encoders.

## Upstream Reference Studied

- **Project:** BGPKIT Parser (`bgpkit/bgpkit-parser`)
- **Repository:** <https://github.com/bgpkit/bgpkit-parser>
- **Commit SHA studied:** `105ce9d942beaf7f57b39795a82be5d09a148407` (v0.26.0 branch, 2026-12-31)
- **Original Copyright:** Copyright (c) 2021 Mingwei Zhang
- **Original License:** MIT License

## IETF RFC Specifications Implemented

- **RFC 1997:** BGP Communities Attribute
- **RFC 2545:** Use of BGP-4 Multiprotocol Extensions for IPv6 Inter-Domain Routing
- **RFC 2918 / RFC 7313:** Route Refresh Capability and Enhanced Route Refresh for BGP-4
- **RFC 4271:** A Border Gateway Protocol 4 (BGP-4)
- **RFC 4360 / RFC 5668:** BGP Extended Communities Attribute (2-octet AS, IPv4, 4-octet AS, Opaque)
- **RFC 4456:** BGP Route Reflection (`ORIGINATOR_ID`, `CLUSTER_LIST`)
- **RFC 4724:** Graceful Restart Mechanism for BGP
- **RFC 4760:** Multiprotocol Extensions for BGP-4 (`MP_REACH_NLRI`, `MP_UNREACH_NLRI`)
- **RFC 5065:** Autonomous System Confederations for BGP (`AS_CONFED_SEQUENCE`, `AS_CONFED_SET`)
- **RFC 5492:** Capabilities Advertisement with BGP-4
- **RFC 5952:** A Recommendation for IPv6 Address Text Representation
- **RFC 6396:** Multi-Threaded Routing Toolkit (MRT) Routing Information Export Format
- **RFC 6793:** BGP Support for Four-Octet Autonomous System (AS) Number Space (`AS4_PATH`, `AS4_AGGREGATOR`)
- **RFC 7911:** Advertisement of Multiple Paths in BGP (ADD-PATH)
- **RFC 8050:** MRT Routing Information Export Format with BGP Additional Path Extensions
- **RFC 8092:** BGP Large Communities Attribute
- **RFC 8654:** Extended Message Support for BGP
- **RFC 8950:** Advertising IPv4 Network Layer Reachability Information (NLRI) with an IPv6 Next Hop
- **RFC 9072:** Extended Optional Parameters Length for BGP OPEN Message

This repository contains no code copied verbatim from `bgpkit/bgpkit-parser`; all Blood
source files are original implementations written to conform byte-for-byte with the IETF
BGP-4 and MRT wire specifications and are licensed under the MIT License (see `LICENSE`).
