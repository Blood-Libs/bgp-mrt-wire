# `bgp_mrt_wire` — Pure Blood BGP-4 & MRT Wire Parser and Encoder

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/bgp-mrt-wire@v0.1.0 --name bgp_mrt_wire` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Complete, clean-room binary parser and encoder for **BGP-4** (RFC 4271 / 4760 / 5492 / 6793 /
7911 / 8092 / 8654 / 9072) and **MRT Routing Information Export Format** (RFC 6396 / 8050:
`TABLE_DUMP_V2`, `BGP4MP`, `BGP4MP_ET`) written in pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — targets native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Zero-copy reader & Copy primitives:** `Reader` (`@derive(Copy)` over `[u8]`) uses
  `std.bytes.load_u{16,32,64}_be` directly; `Ipv4Addr`, `Ipv6Addr`, `Prefix`, `NlriPrefix`,
  `NextHop`, `MrtHeader`, `BgpHeader`, `Community`, `ExtendedCommunity`, `LargeCommunity`, and
  `WireError` are all `@derive(Copy)` with **0 heap allocations** (proven by
  `@budget(max_heap_allocs: 0)` tests).
- **RFC-faithful RIS / RouteViews compatibility:** Supports RFC 6396 §4.3.4 abbreviated
  `MP_REACH_NLRI` inside `TABLE_DUMP_V2` RIB entries as well as full RFC 4760 `MP_REACH_NLRI`,
  RFC 8050 ADD-PATH subtypes, RFC 6793 `AS_PATH` + `AS4_PATH` merging, and RFC 5952 canonical
  IPv6 CIDR formatting.

## Installation

Add `bgp_mrt_wire` to your `package.blood`:

```blood
Package {
    name: "my_bgp_tool"
    src: "."
    deps: [
        Dep { name: "bgp_mrt_wire", git: "https://github.com/Blood-Libs/bgp-mrt-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Decode a Concatenated MRT Stream (RIS / RouteViews)

```blood
let r: bgp_mrt_wire.Reader = bgp_mrt_wire.Reader.new(mrt_bytes)
while !r.is_empty() {
    let rec: bgp_mrt_wire.MrtRecord = bgp_mrt_wire.decode_mrt_record(mut r)?
    match rec.body {
        .TableDumpV2(.PeerIndexTable(pit)) => {
            let n_peers: u64 = pit.peers.len()
        },
        .TableDumpV2(.RibAfi(rib)) => {
            let cidr: str = rib.prefix.format_cidr()
            let n_entries: u64 = rib.entries.len()
        },
        .Bgp4Mp(.Message(mp)) => {
            if mp.message is .Update(upd) {
                let announced: u64 = upd.nlri.len()
            }
        },
        _ => (),
    }
}
```

### Encode & Decode a BGP-4 UPDATE Message

```blood
let upd: bgp_mrt_wire.UpdateMessage = bgp_mrt_wire.UpdateMessage {
    withdrawn_routes: [],
    attributes: [
        bgp_mrt_wire.PathAttribute.from_value(.Origin(.Igp)),
        bgp_mrt_wire.PathAttribute.from_value(.AsPath(bgp_mrt_wire.AsPath.from_sequence([3356u32, 13335u32]))),
        bgp_mrt_wire.PathAttribute.from_value(.NextHop(bgp_mrt_wire.Ipv4Addr.new(192u8, 0u8, 2u8, 1u8))),
        bgp_mrt_wire.PathAttribute.from_value(.LargeCommunities([
            bgp_mrt_wire.LargeCommunity { global_admin: 13335u32, local_data_1: 100u32, local_data_2: 200u32 },
        ])),
    ],
    nlri: [
        bgp_mrt_wire.NlriPrefix.plain(.V4(bgp_mrt_wire.Ipv4Prefix.new(bgp_mrt_wire.Ipv4Addr.new(1u8, 1u8, 1u8, 0u8), 24u8)?)),
    ],
}
let wire: Vec<u8> = bgp_mrt_wire.encode_bgp_message_to_vec(.Update(upd), .Bits32)?
let decoded: bgp_mrt_wire.BgpMessage = bgp_mrt_wire.decode_bgp_message_exact(wire.view_of(), .Bits32, false)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `WireError` taxonomy |
| `net.blood` | `Ipv4Addr`, `Ipv6Addr` (RFC 5952), `Prefix`, `NlriPrefix`, `Afi`, `Safi`, `AsnLength`, `NextHop` |
| `reader.blood` | Zero-copy `@derive(Copy)` `Reader` (`load_u{16,32,64}_be`), NLRI prefix & next-hop codecs |
| `bgp_types.blood` | BGP-4 header, `OpenMessage`, RFC 5492 capabilities, `AsPath` (+ RFC 6793 merge), standard/extended/large communities, `NotificationMessage`, `RouteRefreshMessage` |
| `attributes.blood` | All BGP path attribute codecs (codes 1..10, 14..18, 32, `Unknown`), extended-length promotion, RFC 6396 §4.3.4 abbreviated `MP_REACH_NLRI` |
| `bgp.blood` | Full BGP-4 message decode & encode (`OPEN`, `UPDATE`, `NOTIFICATION`, `KEEPALIVE`, `ROUTE_REFRESH`) |
| `mrt.blood` | MRT Common & `_ET` headers, `TABLE_DUMP_V2` (`PEER_INDEX_TABLE`, `RIB_*`, `RIB_GENERIC`, ADD-PATH), `BGP4MP` / `BGP4MP_ET` |

## Feature Parity vs `bgpkit/bgpkit-parser`

| Area | Feature | Status | Notes |
|---|---|---|---|
| BGP-4 Framing | 19-byte marker/length/type + RFC 8654 extended length | Complete | Rejects bad marker, `OPEN > 4096`, `KEEPALIVE != 19` |
| BGP `OPEN` | Capabilities (codes 1, 2, 5, 6, 64, 65, 69, 70, `Unknown`) + RFC 9072 | Complete | Strict length checks + lossless `Unknown` |
| BGP `UPDATE` | Withdrawn / Announced IPv4 NLRI (plain & ADD-PATH) | Complete | Compact `ceil(len/8)` octets + strict bitmask option |
| Path Attributes | `ORIGIN`, `AS_PATH` (2/4-byte, 4 seg types), `NEXT_HOP`, `MED`, `LOCAL_PREF`, `ATOMIC_AGGREGATE`, `AGGREGATOR`, `COMMUNITIES`, `ORIGINATOR_ID`, `CLUSTER_LIST`, `MP_REACH_NLRI`, `MP_UNREACH_NLRI`, `EXTENDED_COMMUNITIES`, `AS4_PATH`, `AS4_AGGREGATOR`, `LARGE_COMMUNITIES`, `Unknown` | Complete | Extended length flag auto-promoted > 255 B |
| BGP Control | `NOTIFICATION`, `KEEPALIVE`, `ROUTE_REFRESH` (RFC 2918 / 7313) | Complete | Preserves notification data and ORF trailing bytes |
| MRT Common Header | Standard 12-byte & `_ET` 16-byte microsecond headers | Complete | `body_length = wire_length - 4` for `_ET` |
| `TABLE_DUMP_V2` | `PEER_INDEX_TABLE`, `RIB_IPV4/6_UNICAST/MULTICAST` (+ ADD-PATH), `RIB_GENERIC` (+ ADD-PATH) | Complete | Handles both RFC 6396 §4.3.4 abbreviated & full `MP_REACH_NLRI` |
| `BGP4MP` / `BGP4MP_ET` | `STATE_CHANGE*`, `MESSAGE*`, `MESSAGE_*_LOCAL`, `MESSAGE_*_ADDPATH` | Complete | Both 2-byte and 4-byte ASN subtypes, IPv4 & IPv6 |
| Non-core extensions | BMP (RFC 7854), RIS Live JSON, RPKI RTR, EVPN/BGP-LS/FlowSpec NLRIs, legacy `TABLE_DUMP` v1, file decompression (`oneio`) | Out of scope (Phase 2) | Core wire library stays `caps: []` with zero I/O or external deps |

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE)). See [`NOTICE.md`](NOTICE.md) for
upstream attribution to `bgpkit/bgpkit-parser` (MIT) and IETF RFC references.
