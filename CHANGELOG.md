# Changelog

All notable changes to `bgp_mrt_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error taxonomy & network primitives (`error.blood`, `net.blood`, `reader.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `WireError`.
  - Compact `@derive(Copy)` `Ipv4Addr`, `Ipv6Addr` (with RFC 5952 canonical zero compression),
    `IpAddr`, `Ipv4Prefix`, `Ipv6Prefix`, `Prefix`, `NlriPrefix`, `Afi`, `Safi`, `AsnLength`,
    and `NextHop` (`0`, `4`, `16`, `24`, `32`, and `48` byte MP-BGP next-hop encodings).
  - Zero-copy `@derive(Copy)` `Reader` backed by `std.bytes.load_u{16,32,64}_be` with compact
    NLRI prefix decoding, optional strict host-bit validation, and RFC 7911 ADD-PATH support.
- **BGP-4 wire messages & path attributes (`bgp_types.blood`, `attributes.blood`, `bgp.blood`):**
  - 19-byte BGP-4 header codec with 16× `0xFF` marker verification and RFC 4271 / RFC 8654 length
    validation (`OPEN <= 4096`, `KEEPALIVE == 19`, extended messages up to `65535`).
  - `OPEN` message with RFC 5492 capabilities (`Multiprotocol`, `RouteRefresh`, `ExtendedNextHop`,
    `BgpExtendedMessage`, `GracefulRestart`, `FourOctetAs`, `AddPath`, `EnhancedRouteRefresh`,
    `Unknown`) and RFC 9072 extended optional parameters.
  - `UPDATE` message with withdrawn/announced IPv4 NLRI (plain & ADD-PATH) and full path attribute
    codecs: `1 ORIGIN`, `2 AS_PATH` (2/4-byte ASN; `AS_SET`, `AS_SEQUENCE`, `AS_CONFED_SEQUENCE`,
    `AS_CONFED_SET`), `3 NEXT_HOP`, `4 MULTI_EXIT_DISC`, `5 LOCAL_PREF`, `6 ATOMIC_AGGREGATE`,
    `7 AGGREGATOR`, `8 COMMUNITIES` (RFC 1997 + well-known), `9 ORIGINATOR_ID`, `10 CLUSTER_LIST`,
    `14 MP_REACH_NLRI` (including RFC 6396 §4.3.4 abbreviated RIB encoding), `15 MP_UNREACH_NLRI`,
    `16 EXTENDED_COMMUNITIES` (RFC 4360 / 5668), `17 AS4_PATH` (+ RFC 6793 `merge_as4_path`),
    `18 AS4_AGGREGATOR`, `32 LARGE_COMMUNITIES` (RFC 8092), and lossless `Unknown`.
  - `NOTIFICATION`, `KEEPALIVE`, and `ROUTE_REFRESH` (RFC 2918 / 7313) messages.
- **MRT Routing Information Export Format (`mrt.blood`):**
  - Common Header (12 bytes) and Extended Timestamp (`_ET`, 16 bytes) codecs.
  - `TABLE_DUMP_V2` (`PEER_INDEX_TABLE`, `RIB_IPV4_UNICAST/MULTICAST`, `RIB_IPV6_UNICAST/MULTICAST`,
    `RIB_GENERIC`, and RFC 8050 ADD-PATH subtypes 8..=12).
  - `BGP4MP` and `BGP4MP_ET` (`STATE_CHANGE*`, `MESSAGE*`, `MESSAGE_*_LOCAL`, `MESSAGE_*_ADDPATH`).
- **Verification suite (`bgp_tests.blood`, `mrt_tests.blood`, `property_tests.blood`):**
  - 30 unit, RFC wire-vector, `@budget(max_heap_allocs: 0)` zero-allocation, `std.Tape`
    round-trip property, and untrusted/corrupted/truncated fuzz tests.
