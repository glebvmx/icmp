# rattler-icmp handoff

**Starting point** — planning only. Target 0.1.0 is provisional until version and artifact history have been checked.

## First change

Start with two Echo codecs and the shared checksum boundary. Take source and destination addresses from the validated IP context. Return a typed result for malformed or unsupported input. Leave timers and transmission to the caller.

## First acceptance test

Use identifier 7 and sequence 1 with an odd three-byte payload. Compare each family byte for byte with its own reference. In separate copies, flip the final payload bit, truncate the header or change one bit of the IPv6 destination. Each corruption must fail validation without producing a reply.

Keep the first PR small. Link its exact revision, proof report and differential test output from the [roadmap](ROADMAP.md) before checking off any item. Record the pinned dependency versions and the limits of the evidence.
