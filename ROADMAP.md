# rattler-icmp roadmap

[Overview](README.md) · [Next task](HANDOFF.md)

## 0.1.0 · Static router

- [ ] **Wire format.** Decode type, code and body. Encode Echo Request and Echo Reply for both families. Preserve identifier, sequence and all payload bytes. Verify the ICMPv4 checksum and the ICMPv6 checksum including its IPv6 pseudo-header.
- [ ] **Router errors.** Support Destination Unreachable, Time Exceeded and Parameter Problem. Carry the outgoing MTU for IPv4 Fragmentation Needed and IPv6 Packet Too Big. Quote the original packet before changing TTL or Hop Limit. Bound the quotation by the applicable family limit.
- [ ] **Suppression.** Validate the invoking packet before selecting an error. Reject invalid IPv4 checksums even when TTL has expired. Test errors in response to errors, invalid sources, fragments and multicast exceptions per family. Rate-limit generated errors using caller-supplied monotonic time.
- [ ] **NDP interface.** Expose validated ICMPv6 type, code and body plus the original IPv6 context. Route NS and NA to the NDP consumer. Keep neighbor state there.
- [ ] **Proof targets.** Show round trips for supported Echo messages, quotation bounds and absence of output for every suppressed case. Compare accepted bytes and refusal reasons with Go.

## Later

Extend diagnostics and path MTU feedback after the basic router cases pass. Document unsupported types and codes explicitly.

## Specifications

[ICMPv4](https://www.rfc-editor.org/rfc/rfc792) · [IPv4 router errors](https://www.rfc-editor.org/rfc/rfc1812#section-4.3.2) · [Path MTU](https://www.rfc-editor.org/rfc/rfc1191) · [ICMPv6](https://www.rfc-editor.org/rfc/rfc4443)

## Acceptance for the first library release

- [ ] Publish a Bazel module named `rattler_icmp` with an external consumer example. Pin every dependency by version, source revision and digest. Keep clocks, sockets and operating system calls outside the protocol library.
- [ ] Specify public input limits and errors. Check contracts with AnTT and retain at least one deliberately false contract that fails at its stated goal. Document assumptions and unproved properties.
- [ ] Run the same valid and rejected inputs through Rattler and an independent Go reference. Compare bytes, outcomes and state changes where applicable. Keep deterministic vectors, fuzz regressions and benchmark inputs.
- [ ] Run portable checks on GitHub and proof checks in an isolated test environment after independent review of the exact revision. Record revision, logs, one versioned archive and its SHA-256. Verify the archived consumer before claiming compatibility.
